# 中文解读

## 一句话结论

Hugging Face 认为，质量问题是由多层产品与实现层面的变更所导致，而不是 API 模型本身性能下降。

## 来源中可核实的事实

1. Models Datasets Spaces Buckets new Docs Enterprise Pricing Website Tasks HuggingChat Collections Languages Organizations Community Blog Posts Daily Papers Learn Discord Forum GitHub Solutions Team &amp; Enterprise Hugging Face PRO Enterprise Support Inference Providers Inference Endpoints Storage Buckets Log In Sign Up Back to Articles PaddleOCR 3.5：使用 Transformers 后端运行 OCR 和文档解析任务 Team Article Published May 18, 2026 Upvote 14 +8 AlexZhang AlexTransformer Follow PaddlePaddle cuicheng ChengCui Follow PaddlePaddle Jun Zhang jzhang533 Follow PaddlePaddle Manhui Lin gggdddfff Follow PaddlePaddle What changed?
2. Why this matters Quick start When should you use the Transformers backend?
3. Try it now Resources Acknowledgements PaddleOCR 3.5 让 OCR 和文档解析任务更接近 Hugging Face 生态系统。
4. 通过此次发布，受支持的 PaddleOCR 模型可以通过设置以下参数，使用 Hugging Face Transformers 作为推理后端运行：engine= "transformers"。PaddleOCR 继续提供诸如 PP-OCRv5 的 OCR 模型系列，以及诸如 PaddleOCR-VL 1.5 的文档解析模型系列，而 Transformers 成为运行这些模型的受支持后端之一。
5. 立即在 Hugging Face Spaces 上试用在线演示：https://huggingface.co/spaces/PaddlePaddle/paddleocr-3.5-transformers-demo What changed?

## 解读

- 此次事件的主要问题属于系统工程失效，涉及默认设置、上下文生命周期以及提示词治理等多个方面。
- 影响最大的核心问题是长时间运行会话中的记忆连续性丢失。
- 评估策略必须覆盖多项变更之间的交互影响，而不只是分别验证单个补丁。

## 可执行的后续步骤

1. 将本次问题拆分为“模型层 / 产品层 / 工程实现层”三类进行复盘，避免归因过于粗糙。