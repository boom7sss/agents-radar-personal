# Hugging Face 热门模型日报 2026-12-20

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-20 15:42 UTC

---

# Hugging Face 热门模型日报（2026-12-20）

## 一、今日速览

本周榜单由三条主线主导：**Qwen4-35B-A3B 生态**（榜单中出现 6 个衍生版本，下载合计超 6,500 万）、**DeepSeek-V4.1-Flash-1214 系列**、以及 **Lightricks/LTX-2.5** 以 16,443 点赞高居榜首。多模态（image-text-to-text）已占据榜首的近半数席位，说明「理解 + 生成一体」的模型形态正成为默认交付形式。另一方面，Unsloth、AtomicChat、ISTA-DASLab 等 GGUF/量化分发方在榜单中高频出现，量化版本的单周下载量已远超原模型，本地推理需求是当下最大的流量入口。Apple、NVIDIA、Fish Audio 等机构也各有新作上榜，覆盖 3D、语音代理与推理优化。

## 二、热门模型

### 🧠 语言模型（LLM、对话模型、指令微调）

| 模型 | 作者 | 点赞 | 下载 | 说明 |
|---|---|---|---|---|
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 10,854 | 439,362 | Qwen4 MoE 系列（35B 总参数 / 3B 激活），Apache-2.0，榜单中最具号召力的官方基座模型。 |
| [mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | mistralai | 1,883 | 20,465 | Mistral 的 95B-A7B 预览版，主打英法双语对话，vLLM 就绪。 |
| [mistralai/NemoChonk-Flash-422B-A24B-Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview) | mistralai | 696 | 5,548 | NemoChonk 系列的大参数版本，422B 总参 / 24B 激活，同为预览状态。 |
| [ukisai/Swift-Qwen4-35B-A3B](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B) | ukisai | 776 | 7,528 | 基于 Qwen4-35B-A3B 的社区微调，Safetensors 格式、保留 MoE 结构。 |
| [LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) | LoyalAI | 600 | 265,439 | 三值（ternary）量化 LLM，6GB 级体积，主打工具调用与对话。 |
| [nvidia/Nemotron-Labs-Cascade-3-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) | nvidia | 322 | 4,868 | NVIDIA 新一代 Nemotron-H 架构 MoE 文本生成模型。 |
| [GeneralReasoning/Relic-Y2K-20B-Chat](https://huggingface.co/GeneralReasoning/Relic-Y2K-20B-Chat) | GeneralReasoning | 285 | 1,697 | 基于 Qwen3 的 20B 聊天模型，榜单中较早期的社区发布。 |
| [nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4) | nvidia | 395 | 3,690 | Nemotron-3.5 决策模型，NVFP4 精度，面向 vLLM 部署。 |

### 🎨 多模态与生成（图像、视频、音频、文本到X）

| 模型 | 作者 | 点赞 | 下载 | 说明 |
|---|---|---|---|---|
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 16,443 | 3,420,061 | 本周点赞第一。单文件 diffusion 视频模型，覆盖图生视频、文生视频、视频到视频。 |
| [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 4,223 | 121,760 | DeepSeek 官方 V4.1 Flash 版本，兼顾文本与图文输入，是多家社区 GGUF 的基座。 |
| [meta-models/Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | meta-models | 956 | 14,907 | Muse Glimmer 1.5 的 30B 版本，对话与图文理解一体。 |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 1,241 | 11,706 | 音乐生成模型（text-to-audio），支持完整歌曲生成。 |
| [ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) | ideogram-ai | 1,412 | 10,321 | Ideogram 4.6 开发版，diffusers 格式，图像编辑 + 文生图。 |
| [ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) | ideogram-ai | 1,406 | 492,524 | 同一模型的 ComfyUI 单文件版本，下载量是原版近 50 倍，体现工作流消费者的规模。 |
| [fishaudio/realtime1-mini-thinker](https://huggingface.co/fishaudio/realtime1-mini-thinker) | fishaudio | 427 | 2,030 | 实时语音代理模型（audio-text-to-text），面向低延迟 voice-agent 场景。 |
| [naklecha/caramel-2](https://huggingface.co/naklecha/caramel-2) | naklecha | 330 | 5,235 | MLX 格式 TTS 模型，面向 Apple 芯片推理。 |
| [Sandflow/dust-research-v1-9b](https://huggingface.co/Sandflow/dust-research-v1-9b) | Sandflow | 398 | 3,570 | 9B 图文理解模型，标签含 image-to-3d，走跨模态路线。 |

### 🔧 专用模型（代码、数学、医疗、嵌入）

| 模型 | 作者 | 点赞 | 下载 | 说明 |
|---|---|---|---|---|
| [banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF](https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF) | banyohavlusu23 | 555 | 599,064 | Qwen4 基座的编码蒸馏 GGUF，是当前榜单里偏代码能力的代表。 |
| [SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B) | SteelmanLabs | 674 | 5,021 | 0.8B 的 GUI/浏览器操作代理模型，标签含 vla 与 computer use。 |
| [apple/FLiTo](https://huggingface.co/apple/FLiTo) | apple | 583 | 0 | Apple 的 image-to-3d 模型，采用 Gaussian Splatting + MLX，暂无下载记录。 |

### 📦 微调与量化（社区微调、GGUF、AWQ）

| 模型 | 作者 | 点赞 | 下载 | 说明 |
|---|---|---|---|---|
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,436 | 38,873,202 | 本周下载量最高（近 3,900 万），Qwen4-35B-A3B 的 GGUF 分发版本。 |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 4,436 | 15,903,735 | 去限制版 GGUF，下载量约 1,590 万，说明「uncensored」是独立的强需求分支。 |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,523 | 6,218,214 | 学术机构的混合精度 GSQ-RCO 量化，是榜单中方法最新的量化实验之一。 |
| [unsloth/DeepSeek-V4.1-Flash-1214-GGUF](https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF) | unsloth | 515 | 1,618,145 | DeepSeek V4.1 Flash 的 GGUF 版本，下载量约为原模型的 13 倍。 |
| [OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored](https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored) | OpenUncensored | 677 | 7,677 | 同一基座的去限制社区微调版（Safetensors）。 |
| [AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF](https://huggingface.co/AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF) | AtomicChat | 622 | 534,671 | 去限制 + GSQ 量化叠加，展示量化与社区改动的复合分发链路。 |
| [AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF) | AtomicChat | 443 | 648,849 | Muse Glimmer 1.5 30B 的去限制 GGUF。 |
| [unsloth/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) | unsloth | 417 | 950,703 | Muse Glimmer 1.5 30B 的官方系 GGUF 分发。 |
| [meta-models/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF) | meta-models | 239 | 600,942 | 基座方自行发布的 GGUF，与 unsloth 版本同场竞争，下载量约为后者的 63%。 |
| [unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF) | unsloth | 310 | 1,597,000 | Mistral 95B-A7B 预览版的 GGUF，下载量约为原版的 78 倍。 |

## 三、生态信号

**模型家族**：Qwen4-35B-A3B 是本周绝对核心，6 个衍生条目合计下载超 6,500 万，涵盖 GGUF、去限制、编码蒸馏和社区微调；DeepSeek-V4.1-Flash 与 Mistral NemoChonk 形成第二梯队，Muse Glimmer 1.5 则出现了基座方与 Unsloth 同台发布 GGUF 的情况。

**开源权重**：30 个席位几乎全部为开放权重（含 Apache-2.0），且多个产品以「Preview/dev」形态先开放权重再迭代，说明头部厂商把权重发布当作分发与反馈渠道。

**量化与微调**：Unsloth 一人贡献 4 个条目、下载总量最高；AtomicChat 以「去限制 + GSQ 量化」组合快速铺开；ISTA-DASLab 的混合精度 GSQ-RCO 代表学术侧的量化前沿。

## 四、值得探索

1. **[unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)** — 本周下载量近 3,900 万，是当前本地部署 Qwen4 MoE 最主流入口，适合作为本地推理与量化对比的基准。
2. **[ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)** — 混合精度 GSQ-RCO 量化方法，在同类量化版本中下载量达 620 万，是研究新量化方案对 MoE 精度影响的直接样本。
3. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — 16,443 点赞居首，且同时覆盖文生/图生/视频到视频三种模式，是本周多模态生成方向最值得验证的模型。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*