# PaddleOCR 3.5：使用 Transformers 后端运行 OCR 和文档解析任务

Models Datasets Spaces Buckets new Docs Enterprise Pricing Website Tasks HuggingChat Collections Languages Organizations Community Blog Posts Daily Papers Learn Discord Forum GitHub Solutions Team &amp; Enterprise Hugging Face PRO Enterprise Support Inference Providers Inference Endpoints Storage Buckets Log In Sign Up Back to Articles PaddleOCR 3.5：使用 Transformers 后端运行 OCR 和文档解析任务 Team 文章 发布于 2026 年 5 月 18 日 Upvote 14 +8 AlexZhang AlexTransformer Follow PaddlePaddle cuicheng ChengCui Follow PaddlePaddle Jun Zhang jzhang533 Follow PaddlePaddle Manhui Lin gggdddfff Follow PaddlePaddle What changed? Why this matters Quick start When should you use the Transformers backend? Try it now Resources Acknowledgements

PaddleOCR 3.5 让 OCR 和文档解析任务更贴近 Hugging Face 生态系统。通过这次发布，受支持的 PaddleOCR 模型可通过设置以下参数，使用 Hugging Face Transformers 作为推理后端运行：

```python
engine= "transformers"
```

PaddleOCR 继续提供诸如 PP-OCRv5 等 OCR 模型系列，以及诸如 PaddleOCR-VL 1.5 等文档解析模型系列；与此同时，Transformers 成为运行这些模型的受支持后端之一。

在 Hugging Face Spaces 上试用在线演示：
https://huggingface.co/spaces/PaddlePaddle/paddleocr-3.5-transformers-demo

## 有哪些变化？

PaddleOCR 3.5 引入了一个更灵活的推理引擎接口。开发者可以通过 `engine` 参数选择后端，并通过 `engine_config` 传递后端特定选项。

在实践中，这意味着：

用一种简单的方式来理解这一技术栈：

这次发布主要涉及推理后端层：PaddleOCR 继续提供 OCR 和文档解析能力，而 Transformers 为受支持的 PaddleOCR 模型提供了另一种后端选项，使其能够自然地融入以 Hugging Face 为中心的环境中。更大的 Document AI 工作流仍然掌握在开发者和应用构建者手中。

## 为什么这很重要

对于 RAG、Document AI 和文档智能体应用来说，真正困难的部分往往在 LLM 之前就开始了。

开发者首先需要将 PDF、扫描文档、截图、表格、图表、公式以及复杂页面布局转换为可靠的结构化数据。如果这一摄取步骤不够稳健，下游的 LLM 工作流就可能遗漏关键信息、检索到错误的上下文，或产生不可靠的答案。

PaddleOCR 通过提供诸如 PP-OCRv5 等 OCR 系列模型，以及诸如 PaddleOCR-VL-1.5 等文档解析系列模型，帮助应对这一文档摄取挑战。

借助 PaddleOCR 3.5，这些能力现在更容易与以 Transformers 为中心的技术栈连接起来。受支持的 PaddleOCR 模型可以使用 Transformers 后端运行，同时 PaddleOCR 继续在幕后管理 OCR 或文档解析流水线。

对开发者来说，这意味着更少的集成摩擦，以及从文档到下游 RAG、agent、search、analytics 或 automation 工作流的一条更自然的路径。

## 快速开始

安装 PaddleOCR 3.5、PaddleX、Transformers，以及适用于你硬件的兼容 PyTorch 版本。

例如，在 CUDA 12.6 环境中：

```bash
python -m pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu126
python -m pip install "paddleocr==3.5.0" "paddlex==3.5.2" "transformers>=5.4.0"
```

对于 CPU、ROCm 或其他环境，请安装与你目标硬件匹配的 PyTorch 版本。

通过命令行运行：

```bash
paddleocr ocr \
 -i https://paddle-model-ecology.bj.bcebos.com/paddlex/imgs/demo_image/general_ocr_002.png \
 --device gpu:0 \
 --engine transformers
```

或者使用 Python API：

```python
from paddleocr import PaddleOCR

pipeline = PaddleOCR(
    device= "gpu:0" ,
    engine= "transformers" ,
    use_doc_orientation_classify= False ,
    use_doc_unwarping= False ,
    use_textline_orientation= False ,
    engine_config={
        "dtype" : "float32" ,
    },
)

results = pipeline.predict(
    "https://paddle-model-ecology.bj.bcebos.com/paddlex/imgs/demo_image/general_ocr_002.png"
)

for result in results:
    print (result)
```

Hugging Face Space 出于广泛兼容性的考虑使用 `float32`。对于你自己的硬件，你可以通过 `engine_config` 调整后端特定选项：

```python
engine_config = {
    "dtype" : "bfloat16" ,
    "device_type" : "gpu" ,
    "device_id" : 0 ,
    "attn_implementation" : "sdpa" ,
}
```

最佳配置取决于你的模型、硬件和部署环境。

## 什么时候应该使用 Transformers 后端？

当你希望 PaddleOCR 的 OCR 和文档解析能力更自然地融入以 Hugging Face 为中心的技术栈时，可以使用 Transformers 后端。

如果你正在构建 RAG、Document AI、search、analytics 或 agent 应用，并且已经依赖 PyTorch / Transformers 基础设施来进行模型加载、实验、部署或模型制品管理，那么这会特别有用。

当你希望获得以下能力时，Transformers 后端会是一个不错的选择：

当将 OCR 或文档解析吞吐量最大化作为首要目标时，PaddleOCR 默认的 `paddle_static` 后端通常仍是推荐选择。

这次发布并不是要用一个后端替代另一个后端。它的目标是为开发者提供更大的灵活性：使用 PaddleOCR 来获得 OCR 和文档解析能力，并选择最适合你技术栈的推理后端。

## 立即试用

在 Hugging Face Spaces 上试用 PaddleOCR 3.5 Transformers 演示：

https://huggingface.co/spaces/PaddlePaddle/paddleocr-3.5-transformers-demo

在 Hub 上探索 PaddleOCR 模型：

https://huggingface.co/PaddlePaddle/models

PaddleOCR 3.5 让 OCR 和文档解析能力更贴近以 Transformers 为中心的工作流，同时赋予开发者围绕这些能力构建更大规模 Document AI 应用的自由。

## 资源

PaddleOCR 文档：https://www.paddleocr.ai/
PaddleOCR on GitHub：https://github.com/PaddlePaddle/PaddleOCR
Hugging Face 上的 PaddlePaddle 组织：https://huggingface.co/PaddlePaddle
Spaces 上的 PaddleOCR 3.5 Transformers 演示：https://huggingface.co/spaces/PaddlePaddle/paddleocr-3.5-transformers-demo

## 致谢

我们衷心感谢支持 PaddleOCR 3.5 Transformers 集成的 Hugging Face 工程师。