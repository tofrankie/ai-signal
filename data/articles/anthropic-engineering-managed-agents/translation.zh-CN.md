# 扩展托管式 Agent：将“大脑”与“双手”解耦 \ Anthropic

Research Economic Futures Commitments Learn News Try Claude Engineering at Anthropic 扩展托管式 Agent：将“大脑”与“双手”解耦 Published Apr 08, 2026

Harness 会编码一些随着模型改进而逐渐过时的假设。Managed Agents——我们面向长周期 Agent 工作的托管服务——围绕一组在 harness 变化时仍能保持稳定的接口来构建。

按照我们的 docs 开始使用 Claude Managed Agents。Engineering Blog 上一个持续讨论的话题是如何构建有效的 agent，以及如何为长时间运行的工作设计 harness。这些工作的一个共同主线是：harness 会编码关于 Claude 不能独立完成什么的假设。然而，这些假设需要被频繁质疑，因为随着模型改进，它们可能会过时。

举一个例子：在之前的工作中，我们发现 Claude Sonnet 4.5 在感知到自己的上下文限制临近时，会过早地结束任务——这种行为有时被称为“context anxiety（上下文焦虑）”。我们通过在 harness 中加入上下文重置来解决这个问题。但当我们在 Claude Opus 4.5 上使用同一套 harness 时，发现这种行为消失了。重置机制变成了“死重”。

我们预计 harness 会持续演进。因此我们构建了 Managed Agents：Claude Platform 中的一项托管服务，通过一小组接口代表你运行长周期 agent，这些接口旨在比任何特定实现（包括我们今天运行的实现）更长寿。

构建 Managed Agents 意味着要解决计算领域的一个老问题：如何为“尚未被构思出来的程序（ programs as yet unthought of ）”设计系统。几十年前，操作系统通过将硬件虚拟化为抽象概念——process、file——来解决这个问题，这些抽象足够通用，可以支持当时还不存在的程序。抽象比硬件更长寿。read() 命令并不关心它访问的是 1970 年代的磁盘组还是现代 SSD。上层抽象保持稳定，而下层实现可以自由更替。

Managed Agents 遵循同样的模式。我们将一个 agent 的组件虚拟化：session（发生过的一切的只追加日志）、harness（调用 Claude 并将 Claude 的工具调用路由到相关基础设施的循环）、以及 sandbox（Claude 可以在其中运行代码并编辑文件的执行环境）。这使得每个组件的实现都可以在不影响其他组件的情况下被替换。我们对这些接口的形态有明确偏好，但对接口背后运行什么没有偏好。

我们最初把所有 agent 组件都放进一个单独的容器里，这意味着 session、agent harness 和 sandbox 共享同一个环境。这个方法有一些好处，包括文件编辑是直接的 syscall，并且没有需要设计的服务边界。

但把一切都耦合到一个容器里，我们遇到了一个经典的基础设施问题：我们养了一只 pet。在“pets vs cattle”的类比中，pet 是一个有名字、需要手工照料、无法承受丢失的个体，而 cattle 则是可互换的。在我们的场景里，服务器变成了那只 pet；如果一个容器失败，session 就丢了。如果容器无响应，我们就不得不把它“护理”回健康状态。

护理容器意味着要调试那些无响应、卡住的 session。我们唯一的观察窗口是 WebSocket 事件流，但它无法告诉我们故障发生在何处，这导致 harness 的 bug、事件流中的丢包、或容器离线都会表现得一模一样。要弄清楚哪里出了问题，工程师必须在容器内打开一个 shell，但由于该容器往往也包含用户数据，这种做法基本上意味着我们缺乏调试能力。

第二个问题是，harness 假设 Claude 处理的任何东西都与它一起驻留在容器中。当客户要求我们把 Claude 连接到他们的 virtual private cloud 时，他们要么必须将他们的网络与我们的网络对等互联，要么在他们自己的环境中运行我们的 harness。harness 中固化的一个假设，在我们希望把它连接到不同基础设施时变成了问题。

我们最终采用的解决方案是，将我们认为的“大脑”（Claude 及其 harness）与“双手”（执行动作的 sandbox 和工具）以及“session”（session 事件的日志）解耦。每一部分都成为一个对其他部分假设很少的接口，并且每一部分都可以独立失败或被替换。

harness 离开容器。将大脑与双手解耦意味着 harness 不再驻留在容器中。它像调用其他工具一样调用容器：execute(name, input) → string。容器变成了 cattle。如果容器挂了，harness 会将失败捕获为一次工具调用错误并传回给 Claude。如果 Claude 决定重试，一个新容器可以用标准配方重新初始化：provision({resources})。我们不再需要把失败的容器“护理”回健康状态。

从 harness 故障中恢复。harness 本身也变成了 cattle。由于 session 日志位于 harness 之外，harness 中不需要有任何东西在崩溃后仍然存活。当某个 harness 失败时，可以用 wake(sessionId) 启动一个新的 harness，使用 getSession(id) 取回事件日志，并从最后一个事件处继续。在 agent 循环过程中，harness 通过 emitEvent(id, event) 写入 session，以便保留一份持久的事件记录。

安全边界。在耦合式设计中，Claude 生成的任何不可信代码都在与凭证相同的容器里运行——因此一次 prompt injection 只需要说服 Claude 读取它自己的环境即可。一旦攻击者拿到这些 token，就可以启动全新的、不受限制的 session 并把工作委派给它们。缩小权限范围是一个显而易见的缓解措施，但这会编码一个关于 Claude 在有限 token 下“做不到什么”的假设——而 Claude 正变得越来越聪明。结构性修复方案是确保 token 永远无法从运行 Claude 生成代码的 sandbox 中触及。

我们使用了两种模式来确保这一点。Auth 可以与资源绑定打包，或者存放在 sandbox 之外的 vault 中。对于 Git，我们使用每个仓库的访问 token 在 sandbox 初始化期间 clone repo，并把它接到本地 git remote 中。Git push 和 pull 可以在 sandbox 内部工作，而 agent 本身永远不需要处理 token。对于自定义工具，我们支持 MCP，并将 OAuth token 存放在安全的 vault 中。Claude 通过一个专用代理调用 MCP 工具；该代理接收一个与 session 关联的 token。然后代理可以从 vault 中获取对应的凭证，并对外部服务发起调用。harness 永远不会得知任何凭证信息。

长周期任务往往会超过 Claude 上下文窗口的长度，而标准的应对方式都涉及对“保留什么”的不可逆决策。我们在此前关于 context engineering 的工作中探索过这些技术。例如，compaction 让 Claude 保存其上下文窗口的摘要；memory tool 让 Claude 把上下文写入文件，从而实现跨 session 的学习。这可以与 context trimming 配合使用，后者会选择性移除 token，例如旧的工具结果或 thinking blocks。

但这种选择性保留或丢弃上下文的不可逆决策可能导致失败。很难知道未来轮次会需要哪些 token。如果消息经过 compaction 步骤被转换，harness 会把被压缩的消息从 Claude 的上下文窗口中移除，而这些内容只有在被存储时才能恢复。此前的工作探索了通过将上下文存为一个位于上下文窗口之外的对象来解决这一点。例如，上下文可以是 REPL 中的一个对象，LLM 通过写代码对其进行过滤或切片，从而以编程方式访问它。

在 Managed Agents 中，session 提供了同样的收益，作为一个位于 Claude 上下文窗口之外的上下文对象。但上下文不是存储在 sandbox 或 REPL 里，而是持久化存储在 session 日志中。接口 getEvents() 允许大脑通过选择事件流的按位置切片来查询上下文。这个接口可以灵活使用：允许大脑从上次停止读取的位置继续，回退到某个特定时刻前的几个事件以查看前因，或在某个特定动作之前重读上下文。

任何被拉取的事件也可以在传入 Claude 的上下文窗口之前在 harness 中被转换。这些转换可以是 harness 编码的任何内容，包括为了获得高 prompt cache 命中率的上下文组织方式，以及 context engineering。我们将“可恢复的上下文存储”（session）与“任意的上下文管理”（harness）这两类关注点分离，因为我们无法预测未来模型需要何种具体的 context engineering。接口把上下文管理推进到 harness 中，只保证 session 是持久的，并可供查询。

多个大脑。将大脑与双手解耦解决了我们最早的一条客户抱怨。当团队希望 Claude 在他们自有的 VPC 中对资源开展工作时，唯一的路径是与我们的网络做对等互联，因为承载 harness 的容器假设每个资源都在它旁边。一旦 harness 不再位于容器内，这个假设就消失了。同样的变化也带来了性能回报。当我们最初把大脑放进容器里时，就意味着多个大脑需要同样多的容器。对每个大脑而言，在容器被 provision 之前都无法进行推理；每个 session 都要预先支付完整的容器设置成本。每个 session——即便永远不会触及 sandbox 的 session——也必须 clone repo、启动进程、从我们的服务器拉取待处理事件。

这段无效时间会体现在 time-to-first-token (TTFT) 上，它衡量一个 session 在接受工作与产出第一个响应 token 之间等待了多久。TTFT 是用户感受最强烈的延迟。

将大脑与双手解耦意味着只有在需要时，才由大脑通过一次工具调用（execute(name, input) → string）去 provision 容器。因此，一个不需要立刻用到容器的 session 就不必等待容器。只要编排层从 session 日志中拉取了待处理事件，推理就能立即开始。采用该架构后，我们的 p50 TTFT 大约下降了 60%，p95 下降了超过 90%。扩展到多个大脑只意味着启动多个无状态的 harness，并且仅在需要时把它们连接到双手。

多个双手。我们也希望能把每个大脑连接到多个双手。实践中，这意味着 Claude 必须对多个执行环境进行推理，并决定把工作发送到哪里——这比在单一 shell 中操作更难。我们从把大脑放在单一容器中开始，是因为更早的模型还不具备这种能力。随着智能提升，单容器反而成了限制：当那个容器失败时，我们会丢失大脑伸向的每一只手的状态。

将大脑与双手解耦使得每一只手都成为一个工具，execute(name, input) → string：输入一个 name 和 input，返回一个 string。该接口支持任何自定义工具、任何 MCP server，以及我们自己的工具。harness 不知道 sandbox 是容器、手机还是 Pokémon 模拟器。而且因为任何一只手都不与任何一个大脑耦合，大脑之间可以相互传递双手。

我们面临的挑战是一个老问题：如何为“尚未被构思出来的程序”设计系统。操作系统之所以能持续几十年，是因为把硬件虚拟化为足够通用的抽象，以支持当时还不存在的程序。借助 Managed Agents，我们旨在设计一个系统，以容纳围绕 Claude 的未来 harness、sandbox 或其他组件。

Managed Agents 是一个同样精神内核的 meta-harness，对未来 Claude 需要的具体 harness 不持立场。相反，它是一个提供通用接口、允许多种不同 harness 的系统。例如，Claude Code 是一个优秀的 harness，我们在各种任务中广泛使用。我们也展示过，面向特定任务的 agent harness 在狭窄领域表现出色。Managed Agents 可以容纳这些任意一种，并随着时间推移匹配 Claude 的智能水平。

Meta-harness 设计意味着要对 Claude 周边的接口形态有明确偏好：我们预计 Claude 需要操纵状态（session）和执行计算（sandbox）的能力。我们也预计 Claude 将需要扩展到多个大脑和多个双手。我们设计这些接口，使其能够在很长的时间跨度内可靠且安全地运行。但我们不对 Claude 将需要的大脑或双手的数量或位置做任何假设。

作者：Lance Martin、Gabe Cemaj、Michael Cohen。感谢 Nodir Turakulov 和 Jeremy Fox 就这些主题提供的有益交流。特别感谢 Agents API 团队和 Jake Eaton 的贡献。

产品更新、操作指南、社区聚焦等更多内容。每月送达你的收件箱。

如果你希望接收我们每月一期的开发者简报，请提供你的邮箱地址。你可以随时取消订阅。