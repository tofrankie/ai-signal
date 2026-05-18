# 在连续批处理中释放异步性

Models Datasets Spaces Buckets new Docs Enterprise Pricing Website Tasks HuggingChat Collections Languages Organizations Community Blog Posts Daily Papers Learn Discord Forum GitHub Solutions Team &amp; Enterprise Hugging Face PRO Enterprise Support Inference Providers Inference Endpoints Storage Buckets Log In Sign Up Back to Articles 在连续批处理中释放异步性 Published May 14, 2026 Update on GitHub Upvote 45 +39 Rémi Ouazan Reboul ror Follow Pedro Cuenca pcuenq Follow Aritra Roy Gosthipaty ariG23498 Follow Synchronous batching Creating concurrency What is a CUDA stream? Default and non-default streams Back to Continuous Batching Enforcing synchronization What is a CUDA event? Using events in Continuous Batching Filling the vacuum Race conditions Carry-over The full async loop Does it actually work? Conclusion

**TL;DR：**我们解释如何分离 CPU 和 GPU 的工作负载，从而为推理带来巨大的性能提升。

这是高效 LLM 推理系列的第二篇文章。第一篇文章从第一性原理介绍了连续批处理。它引入了一些我们将在此基础上继续使用的概念：KV cache、FlashAttention、attention masks 等。

在 Inference Endpoints 上，一张 H200 每小时大约花费 5 美元。按小时看这并不贵，但如果用上一整天，你就已经要支付 120 美元了。既然如此，你一定希望 GPU 被尽可能充分地利用。我们已经看到，Continuous Batching 会通过调度紧密打包的批次来提升 GPU 利用率，因此不会把计算浪费在 padding 上。但连续批处理没有解决第二种浪费来源：默认情况下，它是同步的。这意味着 CPU 和 GPU 轮流工作：GPU 计算时，CPU 在等待；CPU 准备下一个批次时，GPU 在等待。在一个每秒运行数百步的循环中，这些空闲间隙会不断累积；正如我们将展示的，它们几乎会占到总运行时间的四分之一。为了确保 GPU 100% 的时间都忙于计算，我们需要消除这些间隙。

要做到这一点，我们可以使用异步批处理：我们将把 CPU 的 batch preparation 和 GPU 的 batch compute 解耦，让两者并行运行，从而始终拥有一块高效工作的 GPU 🔥

同步批处理 这就是朴素的同步批处理的工作方式：

当 CPU 准备一个新批次时，它会选择要包含哪些请求，更新 KV cache table，驱逐在前几轮运行中已经结束的请求，并接纳新请求来填补释放出来的空间。完成之后，它将准备好的输入传输到 GPU。GPU 运行其 forward pass，并为每个请求 sample（即选择）一个新 token。结果再返回给 CPU，这样 CPU 就知道每个请求刚刚生成了哪个 token，然后整个循环再次重复。

请注意右侧的红色注释：在 GPU 完成计算后，它会进入空闲状态。下一个批次必须等到 CPU 完成更新步骤后才能开始：对输出 token 进行采样、更新请求状态、重新调度这个批次。

这就是同步批处理的核心低效之处：CPU 和 GPU 轮流工作。GPU 计算时，CPU 空闲；CPU 更新时，GPU 空闲。在任何时候，它们都不会同时进行有用的工作。对于单次 forward pass，这看起来也许只是一个很小的代价；但在一个每秒运行数百步的连续批处理循环中，这些空闲间隙会积累成真实的吞吐损失。

为了展示这一点，我们分析了在使用一个 8B 模型、batch size 为 32、生成 8K tokens 时 CPU 和 GPU 所花费的时间：

如果你也想生成同样类型的图，你可以给 continuous batching 代码加上埋点，导出 CPU 和 GPU 的 activity spans，并使用这个 script。

时间线在绿色（GPU 活跃、CPU 空闲）和红色（CPU 活跃、GPU 空闲）之间交替：两者从不重叠。总生成时间为 300.6 秒，其中有 24.0% 的时间是 GPU 空闲，正在等待 CPU 完成。就 GPU 的视角来看，几乎四分之一的生成时间都被浪费了。这是比较悲观的看法。

比较乐观的看法是：如果我们能够完全消除 CPU 开销，那么生成时间将从 300 秒下降到 228 秒（白赚 24% 的加速！）。这不需要任何新的 kernel 或模型改动，只需要对硬件进行精细的协同。

从根本上说，这个思路很简单：我们需要想办法在 batch N 正在计算时，同时运行 batch N+1 的 batch preparation。但这个简单的想法背后隐藏着一些技术难点：

通过回答这些问题，我们将从零开始构建异步批处理。我们也按照同样的步骤，将其作为 continuous batching 的一部分实现到了 transformers 库中。欢迎查看代码并进行对比！

创建并发 我们的最终目标是让 CPU 和 GPU 操作并发执行。我们需要一种方法来对这些操作进行分类，以便让机器知道哪些操作可以并发运行。我们可以使用 CUDA streams 来实现这一点。

什么是 CUDA stream？为了理解 CUDA 如何对其操作进行排序，我们需要谈谈 CUDA streams。stream 是一个有序队列，其中包含 GPU 操作（kernel launches、memory copies、synchronization barriers），并且这些操作会按照提交顺序执行。每个 GPU 操作总是会被调度到某个 stream 中。同一个 stream 内的操作是顺序执行的：GPU 在前一个操作完成之前，不会启动下一个操作。不同 stream 中的操作彼此独立，因此可以并发运行。举个例子，如果你在 3 个不同的 streams 中启动 3 个操作，执行情况会像这样：

三个操作会在同一时间启动。这是一个轻微的简化：每个 GPU 操作最终都是由 CPU 发起的，而这个发起过程会花费少量时间：找到正确的 kernel、发出调用、把命令从 CPU 传到 GPU，等等。这被称为 CPU launch overhead，而更真实的示意图看起来像这样：

这些操作仍然是并发的，但它们的启动时间会因为每次 CPU launch 的成本而错开。接下来我们会持续展示这些 CPU launch 事件，因为它们确实会消耗时间，而且随着我们过渡到异步工作流，它们能帮助我们追踪“什么在什么时候被 launch 了”。例如，我们经常会检查一个 stream 是否已经 flushed：这意味着该 stream 中的所有操作都已经执行完成。

默认 stream 与非默认 stream 如果你从未在 PyTorch 中显式使用过 CUDA streams，你可能甚至会惊讶于它们的存在。一个典型的 PyTorch 脚本从不提到它们，而且 GPU 操作看起来也并不像是异步的：CPU 似乎总要等 GPU 完成后才继续往下执行。这种感觉是准确的，它来自默认 stream。

当你调用一个 PyTorch 操作而没有指定 stream 时，它会落到默认 stream 上。默认 stream 有一个特殊属性：它是 synchronizing 的。如果某个操作被调度到默认 stream 上，它会等待所有其他 streams 都被 flushed；也就是说，在默认 stream 上的任何单个操作开始之前，GPU 上的所有工作都必须先结束。反过来也成立：任何操作，不管属于哪个 stream，在 launch 之前都要等待默认 stream 被 flushed。

因此，如果你把一个默认 stream 上操作的结果传回 CPU，即使这个传输本应对 CPU 是 non-blocking 的，你的 CPU 仍然会阻塞，直到所有 GPU 操作完成，因为这些操作是调度在默认 stream 上的。这实际上会摧毁你为构建并发所做的一切努力。

这就是为什么我们需要使用非默认 streams。将一个 kernel launch 或一次 non-blocking memory copy 入队之后，控制权会立刻返回给 CPU。GPU 会在后台运行这个操作，但 CPU 不会等待。这回答了我们的第一个问题：为了在 launch GPU 工作后拿回 CPU 控制权，我们需要使用非默认 stream。

在本文的后续部分，我们将假设所有设备间的内存传输都是 non-blocking 的。因此，我们必须自己来同步它们。

回到 Continuous Batching 我们已经确定，不应该让任何 GPU 操作落到默认 stream 上。但问题仍然是：如果我们不用默认 stream，那么应该用哪些 streams？让我们回到同步批处理的那张图：

我们可以识别出三种不同的 GPU 操作：

这意味着我们需要三个 streams：一个用于 compute，一个用于 CPU-to-GPU transfers，另一个用于 GPU-to-CPU transfers。传输彼此独立，因此没有理由把它们串行化，每种传输各用一个独立的 stream。

关于术语的一点说明：在讨论 CPU 和 GPU 时，CUDA 文档中一贯使用的约定是把 CPU 称为 host，把 GPU 称为 device。接下来我们也采用这一约定。CPU-to-GPU transfers 被称为 host-to-device（H2D）transfers，GPU-to-CPU transfers 被称为 device-to-host（D2H）transfers。因此，这三个 streams 分别是 H2D stream、compute stream 和 D2H stream。

现在，让我们尝试使用 streams 以异步方式在 GPU 上 launch 一个批次，并拿回 CPU 控制权。从 CPU 侧，我们执行以下操作：

如果只使用 CUDA streams 来做这件事，那么结果几乎会立刻可用，而且它们是错误的。要理解原因，让我们看看发生了什么：