# Analysis

## One-line Conclusion

Hugging Face acknowledges quality issues were caused by multi-layer product and implementation changes rather than API model degradation.

## Verifiable Facts from Source

1. Models Datasets Spaces Buckets new Docs Enterprise Pricing Website Tasks HuggingChat Collections Languages Organizations Community Blog Posts Daily Papers Learn Discord Forum GitHub Solutions Team &amp; Enterprise Hugging Face PRO Enterprise Support Inference Providers Inference Endpoints Storage Buckets Log In Sign Up Back to Articles PaddleOCR 3.5: Running OCR and Document Parsing Tasks with a Transformers Backend Team Article Published May 18, 2026 Upvote 14 +8 AlexZhang AlexTransformer Follow PaddlePaddle cuicheng ChengCui Follow PaddlePaddle Jun Zhang jzhang533 Follow PaddlePaddle Manhui Lin gggdddfff Follow PaddlePaddle What changed?
2. Why this matters Quick start When should you use the Transformers backend?
3. Try it now Resources Acknowledgements PaddleOCR 3.5 brings OCR and document parsing tasks closer to the Hugging Face ecosystem.
4. With this release, supported PaddleOCR models can run with Hugging Face Transformers as an inference backend by setting: engine= "transformers" PaddleOCR continues to provide OCR model series such as PP-OCRv5 and document parsing model series such as PaddleOCR-VL 1.5 , while Transformers becomes one of the supported backends for running them.
5. Try the live demo on Hugging Face Spaces: https://huggingface.co/spaces/PaddlePaddle/paddleocr-3.5-transformers-demo What changed?

## Interpretation

- The incident is primarily a systems-engineering failure across defaults, context lifecycle, and prompt governance.
- The highest-impact issue is memory continuity loss in long-running sessions.
- Evaluation strategy must include multi-change interaction, not only isolated patch validation.

## Actionable Next Steps

1. 将本次问题拆为“模型层 / 产品层 /工程实现层”三类复盘，避免归因过粗