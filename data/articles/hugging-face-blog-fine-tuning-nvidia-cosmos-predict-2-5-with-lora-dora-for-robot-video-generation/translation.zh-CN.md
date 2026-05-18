# 使用 LoRA/DoRA 微调 NVIDIA Cosmos Predict 2.5 以生成机器人视频

Models Datasets Spaces Buckets new Docs Enterprise Pricing Website Tasks HuggingChat Collections Languages Organizations Community Blog Posts Daily Papers Learn Discord Forum GitHub Solutions Team &amp; Enterprise Hugging Face PRO Enterprise Support Inference Providers Inference Endpoints Storage Buckets Log In Sign Up Back to Articles 使用 LoRA/DoRA 微调 NVIDIA Cosmos Predict 2.5 以生成机器人视频 Enterprise + 文章 发布于 2026 年 5 月 18 日 Upvote 6 Ting-Yun Chang ting-yunc Follow nvidia Miguel Martin miguelmartin-nv Follow nvidia Jonathan Allen nv-spectralflight Follow nvidia Ke Ding kding1 Follow nvidia Pooya Jannaty pjannaty Follow nvidia Motivation Requirements Preparing Data Training VideoDataset Initialize Adapter Loss Optimizer and Scheduler Checkpointing Training Command Running Inference with Your LoRA ImageDataset Loading the Pipeline and LoRA/DoRA Weights Generating initial latent noise Inference Command Evaluation Metrics Sampson Error LLM-as-a-Judge Results Qualitative Analysis Quantitative Analysis Motivation

NVIDIA Cosmos Predict 2.5 是一个大规模世界模型，能够根据文本、图像或视频片段生成在物理上合理的视频。为了使其适配特定领域，例如机器人操作或特定相机视角，团队仍然需要进行有针对性的微调。

训练机器人策略需要演示数据，但收集真实机器人的轨迹既缓慢又昂贵。使用经过微调的视频世界模型生成合成轨迹，提供了一种可扩展的替代方案。然而，对一个 2B 参数模型进行全量微调成本很高，而且有灾难性遗忘通用知识的风险。LoRA 和 DoRA 会将小型可训练适配器模块注入冻结的基础模型中，从而降低内存需求，同时让适配器文件保持小巧、便于移植。这使得在单个 GPU 上进行微调变得切实可行，并且可以在推理时灵活切换不同领域的适配器。

本指南将介绍如何使用 diffusers 和 accelerate 库，通过 LoRA 和 DoRA 对 Cosmos Predict 2.5 进行参数高效微调，并支持单 GPU 与多 GPU 训练。随后，我们会展示如何使用微调后的模型生成用于下游机器人学习任务的合成机器人轨迹。

## 要求

Python 3.10+  
PyTorch 2.5+ with CUDA  
diffusers（会自动拉取 transformers 和 peft）  
accelerate  
可选：安装 wandb 以监控训练  
至少需要一张 80 GB GPU 进行单 GPU 训练；建议使用 8× H100 以获得更快迭代速度

在你的机器上安装依赖：

```bash
pip install -U "diffusers[torch]" transformers accelerate peft wandb
```

## 准备数据

安装 diffusers 后，进入 `examples/cosmos` 以查看示例代码。我们使用与 GR00T Dreams post-training recipe 相同的数据集：

使用 `download_and_preprocess_datasets.sh` 下载并预处理训练集和测试集：

```bash
bash download_and_preprocess_datasets.sh
```

生成的训练数据集目录如下所示：

```text
gr1_dataset/train
├── metas/
│   └── *.txt
├── videos/
│   └── *.mp4
└── metadata.csv
```

eval 数据集是一个扁平目录，其中包含成对的 `.txt` 和 `.png` 文件，对应 `(prompt, image)` 对：

```text
gr1_dataset/test
├── filename1.txt
├── filename1.png
├── filename2.txt
├── filename2.png
└── ...
```

## 训练

在本节中，我们将讲解 `train_cosmos_predict25_lora.py` 中的实现。

### VideoDataset

`VideoDataset` 从 `args.train_data_dir`（在我们的示例中为 `gr1_dataset/train`）中将每个样本加载为一个 `(caption, video)` 对。对于长度超过 `args.num_frames` 的视频，它会在每个 epoch 中随机采样一个长度为 `args.num_frames` 的连续窗口，从而实现时间增强。在内部，来自 `diffusers.video_processor` 的 `VideoProcessor` 会将原始帧调整大小并归一化为形状为 `(channels, frames, height, width)` 的张量。

```python
train_dataset = VideoDataset(
    dataset_dir=args.train_data_dir,
    num_frames=args.num_frames,
    video_size=[args.height, args.width],
)
```

### 初始化适配器

Cosmos Predict 2.5 由三个子模块组成：

在训练期间，所有 VAE、text encoder 和 DiT 权重都会被冻结。LoRA 适配器被注入到 DiT 的注意力投影层（`to_q`、`to_k`、`to_v`、`to_out.0`）和前馈层（`ff.net.0.proj`、`ff.net.2`）中。然后，可训练的 LoRA 参数会被 upcast 到 `float32`，以在 `bf16` 混合精度下保持数值稳定性。

```python
from diffusers import Cosmos2_5_PredictBasePipeline
from peft import LoraConfig

pipe = Cosmos2_5_PredictBasePipeline.from_pretrained(
    "nvidia/Cosmos-Predict2.5-2B",
    revision="diffusers/base/post-trained",
    torch_dtype=torch.bfloat16,
)

# freeze all base weights
dit = pipe.transformer
vae = pipe.vae
text_encoder = pipe.text_encoder
dit.requires_grad_(False)
vae.requires_grad_(False)
text_encoder.requires_grad_(False)

lora_config = LoraConfig(
    r=args.lora_rank,
    lora_alpha=args.lora_alpha,
    target_modules=[
        'to_q',
        'to_k',
        'to_v',
        'to_out.0',
        'ff.net.0.proj',
        'ff.net.2'
    ],
    use_dora=args.use_dora,  # set True to switch to DoRA
)

dit.add_adapter(lora_config)
cast_training_params(dit, dtype=torch.float32)  # LoRA params in fp32
```

传入 `use_dora=True` 会切换到 DoRA。DoRA 会在应用低秩更新之前，将每个权重分解为幅值和方向。训练循环不需要做任何其他改动。

### 损失

Cosmos Predict 2.5 使用 rectified flow：模型被训练去预测一种速度，该速度能够将一个噪声样本线性传输到原始“干净”数据。更具体地说，在时间步 `t`，会在采样得到的噪声水平 `σt` 下构造一个带噪插值 `xt = σt·noise + (1−σt)·clean`，模型学习通过均方误差（MSE loss）来预测目标速度 `noise − clean`。视频的前两帧被用作条件，因此不会向它们的 latent 添加噪声。

训练损失遵循 Cosmos Predict 2.5 所使用的 rectified flow 公式：

```python
# Sample timestep with logit-normal distribution
sigma_t = sample_train_sigma_t(bsz, distribution='logitnormal', device=device)

# Rectified flow interpolates between clean latent and noise
xt = noise * sigma_t + clean_latent * (1 - sigma_t)

# Conditional generation: DiT conditions on the first two frames of the video,
# the timestep, and the prompt embeds
# `cond_indicator` and `cond_mask` have values = 1 for the first two frames
# and 0 for other frames
xt = clean_latent * cond_mask + xt * (1 - cond_mask)
in_timestep = cond_indicator * 0.0001 + (1 - cond_indicator) * sigma_t

# Forward
pred_velocity = dit(
    hidden_states=xt,
    condition_mask=cond_mask,
    timestep=in_timestep,
    encoder_hidden_states=prompt_embeds,
    padding_mask=padding_mask,
    return_dict=False,
)[0]

# MSE loss is computed only on the non-conditioned frames
target_velocity = noise - clean_latent
pred_velocity = target_velocity * cond_mask + pred_velocity * (1 - cond_mask)
loss = F.mse_loss(pred_velocity.float(), target_velocity.float())
```

### Optimizer 和 Scheduler

我们使用 `torch.optim.AdamW` 作为优化器，使用 `diffusers.optimization` 中的 `get_linear_schedule_with_warmup` 作为调度器。该调度器会在 `scheduler_warm_up_steps` 步内对学习率进行线性预热，将其提升到 `scheduler_f_max × learning_rate` 的峰值，然后在剩余的 `num_training_steps` 中线性衰减到 `scheduler_f_min × learning_rate`。

```python
lora_params = [p for p in dit.parameters() if p.requires_grad]
optimizer = torch.optim.AdamW(
    lora_params, lr=args.learning_rate, weight_decay=args.weight_decay
)
lr_scheduler = get_linear_schedule_with_warmup(
    optimizer,
    num_warmup_steps=args.scheduler_warm_up_steps,
    num_training_steps=args.num_training_steps,
    f_min=args.scheduler_f_min,
    f_max=args.scheduler_f_max,
)
```

### Checkpointing

LoRA 权重会每隔 `args.checkpointing_epochs` 个 epoch 以 diffusers 格式保存一次：

```python
if (epoch + 1) % args.checkpointing_epochs == 0:
    if accelerator.is_main_process:
        save_path = os.path.join(args.output_dir, f"checkpoint-{epoch}")
        accelerator.save_state(save_path)
```

`accelerator.save_state()` 会向 `save_path` 写入一个 `pytorch_lora_weights.safetensors` 文件，这就是你在推理时传递给 pipeline 的适配器文件。

### 训练命令

使用提供的 shell 脚本作为起点：

```bash
export MODEL_NAME="nvidia/Cosmos-Predict2.5-2B"
export DATA_DIR="gr1_dataset/train"
export OUT_DIR=YOUR_OUTPUT_DIR
lora_rank=32

accelerate launch --mixed_precision="bf16" train_cosmos_predict25_lora.py \
  --pretrained_model_name_or_path=$MODEL_NAME \
  --revision diffusers/base/post-trained \
  --train_data_dir=$DATA_DIR \
  --train_batch_size=1 \
  --num_train_epochs=500 \
  --checkpointing_epochs=100 \
  --seed=0 \
  --output_dir=$OUT_DIR \
  --report_to=wandb \
  --height 432 --width 768 \
  --allow_tf32 --gradient_checkpointing \
  --lora_rank $lora_rank --lora_alpha $lora_rank
```

`lora_rank` 控制低秩分解的秩。更高的秩意味着更多的可训练参数和更强的表达能力，但代价是更高的内存占用以及更大的适配器文件。我们使用 `rank=32` 作为起点，这会产生约 50M 个可训练参数。

`lora_alpha` 是应用于 LoRA 更新的缩放因子：权重增量在加到冻结的基础权重上之前，会先按 `lora_alpha / lora_rank` 进行缩放。将 `lora_alpha = lora_rank`（如此处所做）会让该缩放因子保持为 1.0，因此 LoRA 更新会以完整强度应用，而不会有额外衰减。

如果要使用 DoRA 而不是 LoRA，请在命令中添加 `--use_dora`。

对于多 GPU 训练，`accelerate` 会自动处理分布。根据我们的经验，在该任务上训练 100 个 epoch 就已经能够得到不错的结果，在单张 H100 上需要 17 小时，在 8 张 H100 GPU 上需要 2.5 小时。

## 使用你的 LoRA 运行推理

训练完成后，使用 `eval_cosmos_predict25_lora.py` 从 eval 数据集生成视频。该脚本会从 `gr1_dataset/test` 中读取成对的 `.png` 和 `.txt` 文件，为每一对生成一个视频，并将 `.mp4` 文件写入 `--output_dir`。

### ImageDataset

`ImageDataset` 将 `.txt` 文件读入为 prompt 字符串，并使用 `diffusers.utils` 中的 `load_image` 将 `.png` 加载为 `PIL.Image.Image`：

```python
def __getitem__(self, idx):
    img_path, txt_path, stem = self.samples[idx]
    image = load_image(img_path)
    with open(txt_path) as f:
        prompt = f.read().strip()
    return {"image": image, "prompt": prompt, "stem": stem}
```

### 加载 Pipeline 和 LoRA/DoRA 权重

```python
from diffusers import Cosmos2_5_PredictBasePipeline

pipe = Cosmos2_5_PredictBasePipeline.from_pretrained(
    "nvidia/Cosmos-Predict2.5-2B",
    revision="diffusers/base/post-trained",
    device_map="cuda",
    torch_dtype=torch.bfloat16,
)
pipe.load_lora_weights("/path/to/lora/checkpoint")
pipe.fuse_lora(lora_scale=1.0)
```

`fuse_lora` 会将适配器权重合并到基础模型中，从而消除 LoRA/DoRA 分解在推理时带来的任何额外开销。

### 生成初始 latent noise

为了保证可复现性，`arch_invariant_rand` 函数通过 NumPy 生成初始 latent noise，从而使噪声不受 GPU 架构影响。如果不关心可复现性，用户无需向 pipeline 提供输入噪声。

```python
# generation starts from random noise with the same shape as the latent
latent_shape = pipe.get_latent_shape_cthw(args.height, args.width, args.num_output_frames)
noises = arch_invariant_rand(
    (args.batch_size, *latent_shape),
    dtype=torch.float32,
    device=args.device,
    seed=args.seed
)

frames = pipe(
    image=image,  # PIL Image: the conditioning first frame
    prompt=prompt,
    num_frames=args.num_output_frames,
    num_inference_steps=args.num_steps,
    height=args.height,
    width=args.width,
    latents=noises,  # optional
).frames[0]

export_to_video(frames, "output.mp4", fps=16)
```

### 推理命令

```bash
export LORA_DIR=YOUR_ADAPTER_DIR
export DATA_DIR="gr1_dataset/test"
export OUT_DIR=YOUR_EVAL_OUTPUT_DIR

python eval_cosmos_predict25_lora.py \
  --data_dir $DATA_DIR \
  --output_dir $OUT_DIR \
  --lora_dir $LORA_DIR \
  --height 432 --width 768 \
  --num_output_frames 93 \
  --num_steps 36 \
  --seed 0
```

如果要在不使用任何 LoRA 的情况下评估基础模型，请省略 `--lora_dir`。

## 评估指标

### Sampson Error

Sampson Error 是一种几何误差指标，用于衡量匹配关键点到其对应极线的距离。在生成视频的场景中，较低的 Sampson error 表示帧间运动（或相机视角间运动）在几何上是一致的。更高的值则表明存在抖动、幻觉运动或多视角不一致问题。

我们遵循 Cosmos Predict evaluation guide，并使用两个指标来评估生成视频的几何质量：