# Granite Embedding Multilingual R2：采用 Apache 2.0 开源许可、支持 32K 上下文的多语言嵌入——100M 以下最佳检索质量

Models Datasets Spaces Buckets new Docs Enterprise Pricing Website Tasks HuggingChat Collections Languages Organizations Community Blog Posts Daily Papers Learn Discord Forum GitHub Solutions Team &amp; Enterprise Hugging Face PRO Enterprise Support Inference Providers Inference Endpoints Storage Buckets Log In Sign Up Back to Articles Granite Embedding Multilingual R2：采用 Apache 2.0 开源许可、支持 32K 上下文的多语言嵌入——100M 以下最佳检索质量 Enterprise Article 发布于 2026 年 5 月 14 日 Upvote 25 +19 Radu Florian hansolosan Follow ibm-granite Parul Awasthy pawasthy Follow ibm-granite Aashka Trivedi aashkaaa Follow ibm-granite Madison Lee kristunlee Follow ibm-granite Enterprise-Ready by Design A Strong Sub-100M Multilingual Model What Changed from R1 Training the Full-Size 311M Model Building the compact 97M Multilingual model Benchmark Results Multilingual Retrieval Speed and Throughput Matryoshka Embeddings (311M) Cross-lingual Retrieval Deployment Options For Framework Integrators Which Model Should You Use? Try The Models TL;DR：两个基于 ModernBERT 的全新 Apache 2.0 多语言嵌入模型——一个 9700 万参数的紧凑模型，在 MTEB Multilingual Retrieval（60.3）上击败了所有开放的 100M 以下多语言嵌入模型；以及一个 3.11 亿参数的全尺寸模型，在 MTEB Multilingual Retrieval 上获得 65.2 分（在 5 亿参数以下的开放模型中排名第 2），并支持 Matryoshka。两者都覆盖 200+ 种语言，针对 52 种语言进行了调优，可处理 32K-token 上下文（是 R1 的 64 倍），并新增了对 9 种编程语言的代码检索支持。

本文包括：Enterprise-Ready by Design · A Strong Sub-100M Multilingual Model · What Changed from R1 · Training the Full-Size 311M Model · Building the compact 97M Multilingual Model · Benchmark Results · Matryoshka Embeddings · Deployment Options · For Framework Integrators · Which Model Should You Use? · Try The Models

多语言嵌入模型一直面临一个持续存在的张力：广泛的语言覆盖通常要以模型规模为代价，而小模型通常又会牺牲语言支持。如果你的工作跨越多种语言——例如在多语言语料上进行 retrieval-augmented generation、跨语言搜索、或国际团队中的代码检索——你很可能不得不在“足够快”的模型和“足够好”的模型之间做出选择。

Granite Embedding Multilingual R2 的发布显著缩小了这一差距。我们发布了两个新的多语言嵌入模型：

这两个模型都支持 200+ 种语言，并针对 52 种语言和编程代码提升了检索质量，支持最长 32,768 tokens 的上下文长度（相比其 R1 前代提升了 64 倍），并在 Apache 2.0 许可下发布。它们开箱即用即可配合 sentence-transformers 和 transformers 使用，不需要特定任务指令，并且可通过仅修改一行模型名称，作为即插即用替代方案兼容 LangChain、LlamaIndex、Haystack 和 Milvus。对于当前使用仅英语默认模型的框架而言，这一行修改就能让其社区中的每位用户获得对 200+ 种语言的支持——无需 API 变更、无需新增依赖、也无需用户端做任何代码改动。两个模型都提供 ONNX 和 OpenVINO 权重，以支持面向 CPU 优化的推理。

其底层编码器是在来自 200+ 种语言的文本上预训练的，因此可以为其中任意语言生成通用嵌入。以下 52 种语言接受了显式的 retrieval-pair 和 cross-lingual 训练，以获得更高质量的检索效果：

Albanian (sq)、Arabic (ar)、Azerbaijani (az)、Bengali (bn)、Bulgarian (bg)、Catalan (ca)、Chinese (zh)、Croatian (hr)、Czech (cs)、Danish (da)、Dutch (nl)、English (en)、Estonian (et)、Finnish (fi)、French (fr)、Georgian (ka)、German (de)、Greek (el)、Hebrew (he)、Hindi (hi)、Hungarian (hu)、Icelandic (is)、Indonesian (id)、Italian (it)、Japanese (ja)、Kazakh (kk)、Khmer (km)、Korean (ko)、Latvian (lv)、Lithuanian (lt)、Malay (ms)、Marathi (mr)、Norwegian (no)、Persian (fa)、Polish (pl)、Portuguese (pt)、Romanian (ro)、Russian (ru)、Serbian (sr)、Slovak (sk)、Slovenian (sl)、Spanish (es)、Swahili (sw)、Swedish (sv)、Tagalog (tl)、Telugu (te)、Thai (th)、Turkish (tr)、Ukrainian (uk)、Urdu (ur)、Uzbek (uz)、Vietnamese (vi)。

此外，这些模型还在编程代码上进行了训练（Python、Go、Java、JavaScript、PHP、Ruby、SQL、C、C++），并支持跨语言代码检索。

Enterprise-Ready by Design  
这两个嵌入模型都基于 IBM 策划的数据集、公开可用的数据，以及内部生成或合成的数据的混合进行训练。训练中使用的公开网络数据经过 IBM 开发的质量控制、去重和治理流程的筛选与过滤，旨在降低下游商业使用中的风险。我们有意避免使用 MS‑MARCO 训练数据集，以及具有明确非商业许可限制的数据集。这些模型使用 GneissWeb 进行预训练——这是一个由 IBM 策划、源自公开可用网络内容的数据集，并使用 IBM 的数据准备与治理工具进行处理——同时还结合了其他 IBM 策划数据源和公开可用数据源。数据集会经过 IBM 的治理审查，以评估许可相关考量、所有权信号以及个人数据风险。这些流程旨在促进负责任使用和企业部署。

A Strong Sub-100M Multilingual Model  
本次发布中最突出的模型是 granite-embedding-97m-multilingual-r2。在 9700 万参数规模下，它在覆盖 18 种语言的 Multilingual MTEB Retrieval 上获得了 60.3 分——这是我们所发现的所有 1 亿参数以下开放多语言嵌入模型中的最高检索分数。同一规模类别中的下一最佳模型 multilingual-e5-small，在同一基准上得分为 50.9——在一个成熟基准上存在 +9.4 分的差距。

它的规模大约只有 3.11 亿全尺寸模型的三分之一，但在多语言、代码和长文档基准上保留了其大部分检索质量——相较于其直接前代，在 MTEB Multilingual Retrieval 上提升了 +12.2 分，这一提升由新架构、更好的训练数据以及一种新颖的剪枝方法共同驱动（下文将详细介绍）。全尺寸的 granite-embedding-311m-multilingual-r2 在同一基准上获得 65.2 分，相比其 R1 前代提升了 +13.0 分。

What Changed from R1  
Granite Embedding Multilingual R1 模型基于 XLM-RoBERTa 编码器构建，上下文窗口为 512 tokens。R2 这一代则是一次从头开始的重建：

ModernBERT 是一种较新的编码器架构，它结合了过去五年 transformer 研究中的技术，对原始 BERT 设计进行了重新审视。这一转变带来了几个实际收益：交替注意力长度可减少长序列上的计算量（显著提升长序列上的吞吐量）；rotary position embeddings 使 32K 上下文窗口成为可能，而无需采用困扰旧架构的位置插值技巧；对 Flash Attention 2.0 的支持则加快了现代 GPU 上的编码速度。

新的多语言 tokenizer 值得特别强调。我们没有复用 XLM-RoBERTa 的 250K-token 词表，而是采用了现有的、在多语言和代码覆盖方面表现强劲的 tokenizer。311M 模型使用 Gemma 3 tokenizer（262K tokens）；97M 模型以 GPT-OSS tokenizer 为起点，并将其剪枝为紧凑的 180K-token 词表，在减少嵌入表参数占用的同时保留广泛的多语言覆盖。tokenizer 的效率比人们意识到的重要得多——32K-token 窗口听起来很惊人，但如果 tokenizer 在编码一段泰语时就消耗掉其中一半，那这个窗口的意义就大打折扣了。

Training the Full-Size 311M Model  
311M 模型是一个 22 层的 ModernBERT 编码器，具有 262K-token 的多语言词表，通过多阶段流水线训练而成：

最终得到的模型在 MTEB Multilingual Retrieval 上得分 65.2，在总体平均分上得分 56.3——相较于其 R1 前代，平均提升 +14.5 分。

Building the compact 97M Multilingual model  
97M 模型通过词表选择和知识蒸馏的组合进行训练：

这种方法在减少模型参数的同时，从多个强教师模型中迁移了特定于检索的知识，而不牺牲语言覆盖范围。最终得到的是一个高效的紧凑模型——在 MTEB Multilingual Retrieval 上得分 60.3，而全尺寸模型为 65.2，同时其体积约小 3 倍。

Benchmark Results  
Multilingual Retrieval 表现覆盖主要基准套件，并按模型大小排序。分数是每个基准中各任务的平均值（越高越好）：

有几点尤其值得注意：

Speed and Throughput  
编码速度对生产工作负载非常重要，特别是在你需要为数百万文档建立索引，或需要低延迟查询编码时。我们在单张 NVIDIA H100 GPU 上、使用 512-token 分块测量了延迟和吞吐量：

97M 模型每秒可编码超过 2,500 个文档——吞吐量与 multilingual-e5-small 相当——同时提供显著更高的检索质量。311M 模型的速度约为 ~1,800 docs/sec，在检索质量上优于 jina-embeddings-v5-text-nano（65.2 对 63.3），同时编码速度超过其 5.5 倍（注意：速度数据是使用最新的 transformer 代码计算的，该版本相较于上一个 4.57 版本存在速度回退——Jina 和 granite 模型都受影响——详见我们的技术报告）。在这里列出的竞争模型中，harrier-oss-v1-270m 在速度和检索分数的组合上表现最佳。

Matryoshka Embeddings (311M)  
311M 模型支持 Matryoshka Representation Learning，这使你可以将嵌入从完整的 768 维截断为 512、384、256 或 128 维，同时仅出现平滑的质量退化。当你关注存储、内存或相似度计算成本时，这非常有用——256 维嵌入仅占 768 维嵌入三分之一的存储空间，而 cosine similarity 的计算成本也会按比例降低。

以下是不同嵌入维度下检索质量的保持情况：

维度缩减带来的质量损失非常小。从 768 维降到 256 维——存储和相似度计算成本减少 3 倍——MTEB Multilingual Retrieval 仅下降 0.5 分（65.2 → 64.7），Code Retrieval 也仅下降 0.5 分（63.9 → 63.4）。即使在 128 维（缩减 6 倍）时，该模型在 MTEB Multilingual Retrieval 上仍然得分 63.7，在 Code 上得分 62.3——保留了其全维度性能的 97% 以上。在实践中，这意味着你可以显著缩减索引大小并降低搜索延迟，而对结果质量的影响极小。（注意，上图中的结果是在 English 和 Multilingual Retrieval 使用 1024 上下文长度、Code 使用 8192 上下文长度进行评估得到的。）

作为对比，311M 模型截断到 384 维（与 97M 模型原生输出维度相同）后，在三个基准上的表现仍然优于 97M 模型。如果你需要 384 维嵌入，并且可以承担 311M 模型的编码成本，那么 Matryoshka 截断是更强的选择。

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer(
    "ibm-granite/granite-embedding-311m-multilingual-r2"
)

# Full 768-dimensional embeddings
full = model.encode(["example text"])
print(full.shape)  # (1, 768)

# Truncated to 384 dimensions
small = model.encode(["example text"], truncate_dim=384)
print(small.shape)  # (1, 384)
```

97M 模型不支持 Matryoshka——384 维本身已经足够紧凑。

Cross-lingual Retrieval  
MTEB Retrieval 中跨语言任务的平均表现。Belebele 衡量 122 种语言间的跨语言段落匹配；MLQA 衡量 7 种语言中的抽取式跨语言问答检索。

311M R2 模型相较于其 R1 前代，在 Belebele 上提升 +4.3，在 MLQA 上提升 +4.1，表明该更大规模模型在这两个基准上都实现了更好的跨语言迁移能力。

97M R2 模型在 Belebele 上得分较低（52.9 对 55.1，−2.2），但在 MLQA 上与其 R1 前代持平（60.5）。Belebele 上的差距是剪枝和词表缩减过程中的一种内在权衡——R2 模型的训练优先考虑了更广泛的 18 语言 MTEB Multilingual Retrieval 集合（在该集合上它比 R1 提升了 +12.2）以及长文档检索（+31.3），而更小的词表（180K 对 250K tokens）和更少的层数（12 对 22）会影响较窄的跨语言迁移任务。如果你的主要使用场景是在大量语言对之间进行跨语言迁移，那么全尺寸 311M 模型是更好的选择。