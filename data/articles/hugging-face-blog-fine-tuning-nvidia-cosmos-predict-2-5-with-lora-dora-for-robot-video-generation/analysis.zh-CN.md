# 中文解读

## 一句话结论

Hugging Face 认为，质量问题是由多层级的产品与实现变更共同导致的，而不是 API 模型本身性能退化所致。

## 可从来源核实的事实

1. Models Datasets Spaces Buckets 新 Docs Enterprise Pricing Website Tasks HuggingChat Collections Languages Organizations Community Blog Posts Daily Papers Learn Discord Forum GitHub Solutions Team & Enterprise Hugging Face PRO Enterprise Support Inference Providers Inference Endpoints Storage Buckets Log In Sign Up Back to Articles Fine-Tuning NVIDIA Cosmos Predict 2.5 with LoRA/DoRA for Robot Video Generation Enterprise + 文章 Published May 18, 2026 Upvote 6 Ting-Yun Chang ting-yunc Follow nvidia Miguel Martin miguelmartin-nv Follow nvidia Jonathan Allen nv-spectralflight Follow nvidia Ke Ding kding1 Follow nvidia Pooya Jannaty pjannaty Follow nvidia Motivation Requirements Preparing Data Training VideoDataset Initialize Adapter Loss Optimizer and Scheduler Checkpointing Training Command Running Inference with Your LoRA ImageDataset Loading the Pipeline and LoRA/DoRA Weights Generating initial latent noise Inference Command Evaluation Metrics Sampson Error LLM-as-a-Judge Results Qualitative Analysis Quantitative Analysis Motivation NVIDIA Cosmos Predict 2.5 是一个大规模世界模型，能够根据文本、图像或视频片段生成在物理上可信的视频。
2. 为了使其适配特定领域，例如机器人操作或特定相机视角，团队仍然需要进行有针对性的微调。
3. 训练机器人策略需要演示数据，但采集真实机器人的轨迹既缓慢又昂贵。
4. 使用微调后的视频世界模型生成合成轨迹，提供了一种可扩展的替代方案。
5. 然而，对一个 20 亿参数模型进行全量微调成本高昂，并且存在灾难性遗忘其通用知识的风险。

## 解读

- 该事件主要是一次跨越默认设置、上下文生命周期和提示词治理的系统工程失效。
- 影响最大的单一问题，是长会话中的记忆连续性丢失。
- 评估策略必须覆盖多项变更之间的交互影响，而不能只验证孤立补丁。

## 可执行的后续步骤

1. 将本次问题拆分为“模型层 / 产品层 / 工程实现层”三类进行复盘，避免归因过于粗糙。