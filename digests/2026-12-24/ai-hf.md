# Hugging Face 热门模型日报 2026-12-24

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-24 17:18 UTC

---

# Hugging Face 热门模型日报（2026-12-24）

## 今日速览

今日榜单由 Qwen4 和 Muse-Glimmer 两个家族主导。Qwen4-35B-A3B 以 11,566 个赞位居榜首，其 GGUF 量化版下载量达 4,334 万，是今日下载量最高的模型。视频与图像生成同样表现强劲：Lightricks LTX-2.5 获 17,086 个赞，为全榜点赞数最高；Black Forest Labs 的 flux-3-image-klein-comfy 获 5,722 个赞。量化分发已成为主流：unsloth、AtomicChat、ISTA-DASLab 三家的 GGUF 版本占据多个席位，且下载量远超基座模型。此外，Apple 的 FLiTo（图像转 3D 高斯泼溅）和 Google 的生物医学嵌入模型 embeddinggemma-biomed 显示，垂直方向的新品类也在上升。

## 热门模型

### 🧠 语言模型（LLM、对话、指令微调）

- **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)** — Qwen｜11,566 赞｜516,189 下载
  Qwen 第四代 MoE 模型（35B 总参数、3B 激活），apache-2.0 开源，榜单点赞第一，同时也是被量化生态广泛二次分发的核心基座。

- **[deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)** — deepseek-ai｜4,947 赞｜195,267 下载
  DeepSeek V4.1 Flash 版本，标注为文本生成兼图像文本理解，是仅次于 Qwen4 的高关注度官方基座。

- **[nvidia/Nemotron-Labs-Cascade-3-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B)** — nvidia｜992 赞｜16,410 下载
  NVIDIA Nemotron-H 架构的 Cascade 第三代 MoE 模型（30B-A3B），是厂商官方发布的文本生成模型。

- **[zai-org/GLM-5.4](https://huggingface.co/zai-org/GLM-5.4)** — zai-org｜726 赞｜4,275 下载
  GLM-5.4，采用 `glm_loop` 架构标签，点赞高但下载量仍小，属于刚发布、刚开始获取关注的新版本。

- **[tencent/Hy4.1-flash](https://huggingface.co/tencent/Hy4.1-flash)** — tencent｜237 赞｜167 下载
  腾讯混元 Hy4.1 Flash，下载量极低，仅 167 次，说明榜单上升是靠点赞数拉升，而不是实际使用量。

- **[GeneralReasoning/Relic-Y2K-20B-Chat](https://huggingface.co/GeneralReasoning/Relic-Y2K-20B-Chat)** — GeneralReasoning｜499 赞｜3,951 下载
  基于 Qwen3 的 20B 对话模型，是社区对旧模型的复刻；属于小众创意项目，下载量仍比较低。

- **[LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb)** — LoyalAI｜926 赞｜432,159 下载
  三值（ternary）量化模型，6GB 体量并支持工具调用，说明超低比特、可广泛部署的路线仍受关注。

- **[HuggingFaceSwarms/SmolSwarm-9B](https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B)** — HuggingFaceSwarms｜428 赞｜2,970 下载
  基于 Qwen3.5 的 9B「群集（swarm）」模型，标签中包含 image-text-to-text 任务声明，是它被关注的亮点。

- **[FermionResearch/Neutrino-2](https://huggingface.co/FermionResearch/Neutrino-2)** — FermionResearch｜193 赞｜802 下载
  looped 推理模型，带有 reasoning 标签，属于架构实验类项目，热度主要来自研究社区。

### 🎨 多模态与生成（图像、视频、音频、文本到X）

- **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — Lightricks｜17,086 赞｜3,709,219 下载
  全榜点赞数与下载量双高的视频生成模型，覆盖图生视频、文生视频、视频生视频，是今日最热门单品。

- **[black-forest-labs/flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy)** — black-forest-labs｜5,722 赞｜1,088,242 下载
  FLUX-3 系列的 ComfyUI 单文件 Diffusion 版本，主打图像生成与编辑，是图像方向的头部发布。

- **[ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy)** — ideogram-ai｜1,680 赞｜569,254 下载
  Ideogram 4.6 dev 的 ComfyUI 版本，继续沿着可编辑、出图的实用型图像模型路线发展。

- **[ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash)** — ACE-Music｜1,436 赞｜15,587 下载
  面向歌曲生成（music / song generation）的文本到音频模型，是音频赛道中少见的独立新秀。

- **[DataifyResearch/Minimax-h3_Singularity_V3](https://huggingface.co/DataifyResearch/Minimax-h3_Singularity_V3)** — DataifyResearch｜366 赞｜543,032 下载
  参考图生视频并带音频的视频生成模型，下载量远超点赞数，说明它已被大量社区试用。

- **[mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)** — mistralai｜2,631 赞｜38,728 下载
  Mistral 的 NemoChonk 系列预览版，95B 总参数、7B 激活，支持 vLLM 与对话、多模态，是多模态 MoE 的新旗舰。

- **[mistralai/NemoChonk-Flash-422B-A24B-Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)** — mistralai｜943 赞｜9,847 下载
  同系列 Flash 超大规模预览（422B-A24B），点赞虽然高但下载仍低，仍属于前瞻性发布。

- **[meta-models/Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)** — meta-models｜1,747 赞｜54,301 下载
  Muse Glimmer 1.5 的 30B 多模态基座，是今日被二次分发最多的家族之一，已衍生出 GGUF 和 NVFP4 多个版本。

### 🔧 专用模型（代码、数学、医疗、嵌入）

- **[google/embeddinggemma-biomed](https://huggingface.co/google/embeddinggemma-biomed)** — google｜384 赞｜2,171 下载
  基于 EmbeddingGemma2 的生物医学特征抽取模型，面向领域检索与嵌入，是今日榜单中唯一明确的医疗垂直发布。

- **[apple/FLiTo](https://huggingface.co/apple/FLiTo)** — apple｜973 赞｜83,371 下载
  单图转 3D 高斯泼溅（Gaussian Splatting）模型，同时提供 MLX 支持，属于 3D 生成细分中少见、能引起注意的新模型。

### 📦 微调与量化（社区微调、GGUF、AWQ、低比特）

- **[unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)** — unsloth｜4,743 赞｜43,338,531 下载
  全榜下载量最高的模型，Qwen4-35B 的 GGUF 版本，单周 4,334 万次下载，量化分发成为事实上的消费入口。

- **[AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF)** — AtomicChat｜4,897 赞｜18,367,321 下载
  去审查（uncensored）版 Qwen4 的 GGUF 版本，下载量 1,837 万，说明社区对去限制微调需求强烈。

- **[ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)** — ISTA-DASLab｜2,744 赞｜7,071,656 下载
  学术实验室的 GSQ + RCO 混合精度量化，是 Qwen4 GGUF 的另一条主流版本，强调量化方法本身。

- **[unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF)** — unsloth｜545 赞｜3,033,715 下载
  Mistral NemoChonk Nano 的 GGUF 版本，下载量是原版近 80 倍，量化版对实际使用拉动显著。

- **[AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF)** — AtomicChat｜986 赞｜3,311,434 下载
  Muse-Glimmer 1.5 的去审查 GGUF，使用 imatrix 与混合精度，下载量高于官方 GGUF 版本。

- **[unsloth/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF)** — unsloth｜865 赞｜2,784,389 下载
  Muse-Glimmer 1.5 的 GGUF 版本，延续 unsloth 对热门多模态模型的量化快速跟进策略。

- **[meta-models/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF)** — meta-models｜466 赞｜1,573,580 下载
  官方自发的 GGUF 版本，并与 arxiv 引用关联，显示厂商开始主动发布量化产物。

- **[ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF)** — ISTA-DASLab｜384 赞｜538,169 下载
  同实验室的 GSQ-RCO 混合精度量化，说明这类方法正被扩展到多模态模型。

- **[meta-models/Muse-Glimmer-1.5-30B-NVFP4](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4)** — meta-models｜346 赞｜26,538 下载
  基于 modelopt 的 NVFP4 量化感知训练版本，指向 NVIDIA 的低精度格式生态。

- **[jesdga/Mistral-5-Nano-Basalt](https://huggingface.co/jesdga/Mistral-5-Nano-Basalt)** — jesdga｜424 赞｜895,182 下载
  社区对 NemoChonk-Nano 的量化改造版本（basalt / mistral5），下载量近 90 万，反映第三方对官方 MoE 的快速二次加工。

- **[nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF)** — nvidia｜226 赞｜26,381 下载
  NVIDIA 4B 模型官方 GGUF 版本，面向 llama.cpp 本地推理。

## 生态信号

今日榜单呈现三个清晰趋势。**模型家族集中度高**：Qwen4-35B-A3B 与 Muse-Glimmer 1.5-30B 两个基座共衍生出 7 个榜单条目，覆盖 GGUF、GSQ-RCO、NVFP4、去审查微调等多种形态；Mistral NemoChonk、Lightricks LTX-2.5 也各有跟进条目，呈现“一个基座加一轮量化再分发”的标准节奏。**开源权重仍是主流基线**：Qwen、DeepSeek、Mistral、NVIDIA、腾讯、Google、Apple 均以完整权重发布，其中 Qwen4 采用 apache-2.0 许可；厂商（如 Meta、NVIDIA）也开始主动产出 GGUF 和 NVFP4 版本，通过标准格式直接参与分发。**量化生态高度活跃**：unsloth 的 Qwen4 GGUF 单周下载 4,334 万，AtomicChat 的去审查版下载 1,837 万；下载量常达基座的 10 倍以上，GSQ-RCO（ISTA-DASLab）与 NVFP4、三值（LoyalAI）展示出从学术方法到 NVFP4 硬件格式的低精度探索仍在加速；社区去审查微调是仅次于官方量化的第二大需求来源。

## 值得探索

1. **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**（含 [unsloth GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)）— 榜单点赞第一，同时也是被量化生态二次分发最多的模型，apache-2.0 许可使其可信度较高；建议同时取基座与 GGUF 版本，以此作为本周推理与量化研究的基准。

2. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — 点赞 17,086、下载 370 万，是全榜最热单品，并同时覆盖图生视频、文生视频、视频生视频三条路径；如果本周只关注一个非语言模型，就是它。

3. **[apple/FLiTo](https://huggingface.co/apple/FLiTo)** — 图像转 3D 高斯泼溅且附带 MLX 支持，在 LLM 与视频之外提供了差异化品类，适合作为“3D 生成是否能跨入主流”的风向观察点。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*