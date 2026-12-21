# Hugging Face 热门模型日报 2026-12-21

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-21 19:50 UTC

---

# Hugging Face 热门模型日报
**日期：2026-12-21 | 数据来源：Hugging Face Hub 周点赞榜（Top 30）**

---

## 今日速览

本节判断优先看下载量和点赞，而不只看点赞排序。Qwen4-35B-A3B 系列主导本周榜单：官方权重有 11,050 个赞，其 GGUF 衍生版本（unsloth/AtomicChat/ISTA-DASLab 等）合计下载超过 6,300 万次，是生态中最大的量化下游。生成式视频与图像仍然是榜单中点赞成绩最突出的类别，Lightricks/LTX-2.5（16,631 赞）与 black-forest-labs/flux-3-image-klein-comfy（5,459 赞）领先。三大 AI 实验室的新旗舰模型（DeepSeek-V4.1-Flash、Mistral NemoChonk、Meta Muse-Glimmer 1.5）都集中在 image-text-to-text 赛道，单模态纯语言模型在榜单顶部占据的比例明显下降。此外，出现两种清醒的生态信号：一是无审查与三元量化（ternary）社区变体的活跃；二是 Apple 的 FLiTo（image-to-3d）等新模态方向已有模型上榜，但下载量仍为零，说明处于早期发现阶段。

---

## 热门模型

### 🧠 语言模型（LLM、对话模型、指令微调）

* **Qwen/Qwen4-35B-A3B** — Qwen | 👍 11,050 | ⬇️ 455,790
  https://huggingface.co/Qwen/Qwen4-35B-A3B
  Apache-2.0 的 Qwen4 MoE（qwen4_moe）模型，参数为 350 亿、激活参数为 30 亿；它以官方权重获得本周最高点赞数，同时支撑了整个榜单中数量最多的 GGUF 衍生版本。

* **nvidia/Nemotron-Labs-Cascade-3-30B-A3B** — nvidia | 👍 681 | ⬇️ 7,907
  https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B
  NVIDIA 的 Cascade 3 MoE 文本生成模型（nemotron_h 架构），是本周少数以纯文本生成为主要任务而进入榜单的模型之一。

* **LoyalAI/loyal-6gb** — LoyalAI | 👍 692 | ⬇️ 302,373
  https://huggingface.co/LoyalAI/loyal-6gb
  三元（ternary）量化的 GGUF 对话模型，支持 tool-use，用于在约 6GB 级的显存占用下运行；下载量远超点赞数，说明被大量实际部署。

* **GeneralReasoning/Relic-Y2K-20B-Chat** — GeneralReasoning | 👍 353 | ⬇️ 2,119
  https://huggingface.co/GeneralReasoning/Relic-Y2K-20B-Chat
  基于 qwen3 的 20B 聊天模型微调，定位为社区推理、对话向的独立作品。

* **nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4** — nvidia | 👍 462 | ⬇️ 4,033
  https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4
  NVIDIA 的 Nemotron-3.5 决策场景 8B 模型，以 NVFP4 低精度格式发布，并标注为兼容 vllm。

* **jesdga/Mistral-5-Nano-Basalt** — jesdga | 👍 288 | ⬇️ 605,154
  https://huggingface.co/jesdga/Mistral-5-Nano-Basalt
  基于 Mistralai/NemoChonk-Nano-95B-A7B-Preview 的量化衍生（标签含 basalt、moe）；下载量可观，是社区早期跟进官方预览模型的案例。

### 🎨 多模态与生成（图像、视频、音频、文本到X）

* **Lightricks/LTX-2.5** — Lightricks | 👍 16,631 | ⬇️ 3,497,587
  https://huggingface.co/Lightricks/LTX-2.5
  本周榜单点赞数最高（16.6k）的模型，是覆盖图生视频、文生视频、视频生视频和图文生视频的扩散模型，采用单文件格式。

* **black-forest-labs/flux-3-image-klein-comfy** — black-forest-labs | 👍 5,459 | ⬇️ 1,026,350
  https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy
  FLUX 系列的图像生成、编辑模型，以 ComfyUI 单文件形式发布，下载量突破百万，是图像侧的主要热门模型。

* **deepseek-ai/DeepSeek-V4.1-Flash-1214** — deepseek-ai | 👍 4,486 | ⬇️ 134,345
  https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214
  DeepSeek V4.1 Flash 旗舰模型，同时具备 text-generation 与 image-text-to-text 能力，是本周被社区量化、去审查最积极的模型基座。

* **mistralai/NemoChonk-Nano-95B-A7B-Preview** — mistralai | 👍 2,157 | ⬇️ 24,547
  https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview
  Mistral 的 NemoChonk Nano 预览版，95B 总参、7B 激活，支持 vLLM，面向英/法双语对话，属于高影响力的预览发布。

* **ideogram-ai/Ideogram-4.6-dev-Comfy** — ideogram-ai | 👍 1,494 | ⬇️ 509,410
  https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy
  Ideogram 4.6 开发版的 ComfyUI 单文件，主打图像编辑，下载量过 50 万。

* **meta-models/Muse-Glimmer-1.5-30B** — meta-models | 👍 1,269 | ⬇️ 24,309
  https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B
  Meta 的 Muse-Glimmer 1.5 30B 多模态对话模型，官方原始权重，是 Muse-Glimmer 家族本周上榜的多个条目之一。

* **ACE-Music/ACE-Music-V1-Flash** — ACE-Music | 👍 1,305 | ⬇️ 12,592
  https://huggingface.co/ACE-Music/ACE-Music-V1-Flash
  文本到音乐、歌曲生成的音频模型，是本周 text-to-audio 品类的唯一上榜者。

* **mistralai/NemoChonk-Flash-422B-A24B-Preview** — mistralai | 👍 786 | ⬇️ 6,537
  https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview
  NemoChonk 家族的 422B 总参、24B 激活 Flash 预览版，主打大规模 MoE 多模态推理。

* **fishaudio/realtime1-mini-thinker** — fishaudio | 👍 480 | ⬇️ 2,222
  https://huggingface.co/fishaudio/realtime1-mini-thinker
  fish-omni 架构的实时语音智能体模型，任务是 audio-text-to-text，是语音交互路线上的新条目。

* **naklecha/caramel-2** — naklecha | 👍 387 | ⬇️ 5,929
  https://huggingface.co/naklecha/caramel-2
  MLX 格式的轻量 TTS 模型，代表 Apple Silicon 本地语音合成一路。

* **apple/FLiTo** — apple | 👍 718 | ⬇️ 0
  https://huggingface.co/apple/FLiTo
  从图像生成三维模型的 3D 高斯泼溅模型，提供 mlx 支持；点赞 700+ 而下载为 0，说明刚上线、仍在早期观察阶段。

* **Sandflow/dust-research-v1-9b** — Sandflow | 👍 443 | ⬇️ 3,882
  https://huggingface.co/Sandflow/dust-research-v1-9b
  基于 qwen3_5 的 9B 多模态研究模型，标签同时覆盖 image-text-to-text 与 image-to-3d。

### 🔧 专用模型（代码、数学、医疗、嵌入）

* **banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF** — banyohavlusu23 | 👍 605 | ⬇️ 708,467
  https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF
  以 Qwen4-35B-A3B 为基座、用 Fable-5 数据做代码能力蒸馏的 GGUF 版本；下载量已超过 70 万，是本周最明确的代码专用微调。

* **SteelmanLabs/Dexter-1-0.8B** — SteelmanLabs | 👍 715 | ⬇️ 5,267
  https://huggingface.co/SteelmanLabs/Dexter-1-0.8B
  0.8B 的机器人、VLA 模型，面向 computer use、browser use 与 GUI agents；点赞数相对下载量更高，属于新兴 agent 基础设施品类。

### 📦 微调与量化（社区微调、GGUF、AWQ）

* **unsloth/Qwen4-35B-A3B-GGUF** — unsloth | 👍 4,510 | ⬇️ 40,032,138
  https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF
  本周下载量最高（4,000 万+）的条目，是 Qwen4 MoE 的官方量化基座在大批量 GGUF 场景中的主力分发包。

* **AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF** — AtomicChat | 👍 4,577 | ⬇️ 16,469,910
  https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF
  Qwen4-35B-A3B 的去审查 GGUF 版本，下载 1,600 万+；与官方版形成直接对照，是社区对齐改动最集中的产品。

* **ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF** — ISTA-DASLab | 👍 2,593 | ⬇️ 6,395,718
  https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF
  学术团队做的混合精度 GSQ-RCO 量化版本，说明 Qwen4 的量化已是方法论研究课题，而不只是分发通道。

* **unsloth/DeepSeek-V4.1-Flash-1214-GGUF** — unsloth | 👍 574 | ⬇️ 1,735,781
  https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF
  DeepSeek-V4.1-Flash-1214 的 unsloth GGUF 量化，下载量已达 170 万+。

* **unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF** — unsloth | 👍 376 | ⬇️ 2,414,194
  https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF
  Mistral NemoChonk Nano 预览版的 GGUF 版本，支持英/法双语，下载 240 万+。

* **AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF** — AtomicChat | 👍 655 | ⬇️ 1,335,499
  https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF
  Muse-Glimmer 1.5 30B 的去审查量化版本，采用 imatrix、GSQ、RCO 混合精度方案，是去审查、量化与混合精度几种做法结合的样本。

* **meta-models/Muse-Glimmer-1.5-30B-GGUF** — meta-models | 👍 306 | ⬇️ 934,142
  https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF
  Meta 官方直接发布的 GGUF 版本（标签引用了两篇 arXiv 论文）；这说明厂商开始把量化当第一等交付物，而不只交给社区。

* **OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored** — OpenUncensored | 👍 759 | ⬇️ 8,501
  https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored
  DeepSeek-V4.1-Flash 的全精度（非 GGUF）去审查版本，与 AtomicChat 的 GGUF 版本一起构成同一基座的两条社区对齐分支。

* **AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF** — AtomicChat | 👍 687 | ⬇️ 614,641
  https://huggingface.co/AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF
  同一基座的去审查加 GSQ 量化版本，下载 61 万+。

---

## 生态信号

Qwen4-35B-A3B 是本周生态的核心枢纽：官方模型以 11k 点赞在前，五六个量化衍生版本合计下载超过 6,300 万次，连带出现去审查、GSQ-RCO 混合精度、代码蒸馏三种下游形态，说明“一个 MoE 基座、一个量化分发层、多个顶层层”已成为主流生产方式。Muse-Glimmer 1.5 与 NemoChonk 家族的衍生条目数超过官方条目数；Muse-Glimmer 由 Meta 官方直接发布 GGUF，表明量化正在从社区行为转为厂商交付的一部分。Nemotron、DeepSeek、Qwen、Mistral 都开源权重，榜单顶部几乎没有闭源模型，竞争焦点已从“是否开源”转向“量化友好度与下游可改造性”。值得注意的是去审查分支的规模：AtomicChat、OpenUncensored 在 Qwen4 与 DeepSeek-V4.1 两条线上都做出了高下载版本，社区对齐改造的活跃度不容忽视。

---

## 值得探索

1. **ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF**（👍 2,593 | ⬇️ 6,395,718）
   https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF
   学术团队产出的混合精度量化方案，又有 600 万级下载作为验证；如果关注量化方法本身，而不是仅使用现成 GGUF，这是本周信息量最大的样本；可与 AtomicChat 的同类技术版本对照。

2. **Lightricks/LTX-2.5**（👍 16,631 | ⬇️ 3,497,587）
   https://huggingface.co/Lightricks/LTX-2.5
   点赞数明显领先全榜，并且同时覆盖图像、视频与“图文到视频”多种生成路径，是验证视频生成当前能力上限与工作流成熟度的首选模型。

3. **apple/FLiTo**（👍 718 | ⬇️ 0）
   https://huggingface.co/apple/FLiTo
   3D 高斯泼溅的图像到 3D 模型，并且有 MLX 支持；下载为 0，但点赞为 718，说明它属于“已被注意到、尚未被复用”的早期新模态方向；适合做技术预研，而不是生产部署。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*