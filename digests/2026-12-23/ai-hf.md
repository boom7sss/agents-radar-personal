# Hugging Face 热门模型日报 2026-12-23

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-23 17:23 UTC

---

# Hugging Face 热门模型日报（2026-12-23）

数据来源：Hugging Face Hub 周点赞榜 Top 30。

---

## 一、今日速览

今日榜首由 **Qwen/Qwen4-35B-A3B**（11,403 赞、49.6 万下载）领跑语言模型赛道；**Lightricks/LTX-2.5** 以 16,926 赞成为全榜点赞最高模型，视频生成热度依然领先。生态最显著的结构性现象是“上游发布 → 社区量化/微调”的分工：Qwen4-35B-A3B 与 Muse-Glimmer-1.5-30B 两个基座各自衍生出 4~6 个 GGUF 量化版本，其中 unsloth 的 Qwen4 GGUF 下载量已达 4,229 万。多模态（image-text-to-text）仍占榜 30 中的近半，而 ComfyUI 单文件 diffusion 格式正在成为图像生成分发的主流载体。同时 NVFP4 量化与 QAT 开始出现在 NVIDIA 与 Meta 的官方发布中。

---

## 二、热门模型

### 🧠 语言模型（LLM、对话模型、指令微调）

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 11,403 | 496,288 |
| [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 4,809 | 175,509 |
| [mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | mistralai | 2,494 | 34,632 |
| [meta-models/Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | meta-models | 1,600 | 45,627 |
| [mistralai/NemoChonk-Flash-422B-A24B-Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview) | mistralai | 901 | 8,832 |
| [nvidia/Nemotron-Labs-Cascade-3-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) | nvidia | 888 | 14,012 |
| [zai-org/GLM-5.4](https://huggingface.co/zai-org/GLM-5.4) | zai-org | 330 | 328 |
| [GeneralReasoning/Relic-Y2K-20B-Chat](https://huggingface.co/GeneralReasoning/Relic-Y2K-20B-Chat) | GeneralReasoning | 448 | 3,354 |
| [HuggingFaceSwarms/SmolSwarm-9B](https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B) | HuggingFaceSwarms | 386 | 2,471 |

**说明：**
- **Qwen/Qwen4-35B-A3B** — Qwen4 MoE 旗舰，Apache-2.0，榜内最高赞；它是全榜下游量化与微调流量的最大来源。
- **DeepSeek-V4.1-Flash-1214** — DeepSeek V4.1 系列的新检查点，主打 text-generation，点赞与下载双高，是开源前沿模型的代表发布。
- **NemoChonk-Nano-95B-A7B-Preview** — Mistral 预览版，95B 总参数 / A7B 激活，已经使用 vLLM 并包含英、法语标签；相对低下载量与高点赞量说明它处在早期观察期。
- **Muse-Glimmer-1.5-30B** — Meta 的新系列 Muse Glimmer 的 1.5 版本基座，下载量（45,627）超过点赞，是实用型热度的表现，并衍生出多套 GGUF/NVFP4。
- **NemoChonk-Flash-422B-A24B-Preview** — Mistral 超大规模预览（422B/A24B），下载量仅 8,832，更像是为生态预告提供试水。
- **Nemotron-Labs-Cascade-3-30B-A3B** — NVIDIA 的 MoE 文本生成模型，关注度中等但下载量处于合理水平。
- **GLM-5.4** — zai-org 新发布的 MoE（glm_loop 架构），下载仅 328，属于刚发布的观察窗口期。
- **Relic-Y2K-20B-Chat** — 社区基于 Qwen3 的 20B 对话模型，早期探索性质。
- **SmolSwarm-9B** — HuggingFaceSwarms 的 9B 小模型（qwen3_5 架构），主打 swarm 方向。

---

### 🎨 多模态与生成（图像、视频、音频、文本到 X）

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 16,926 | 3,635,176 |
| [black-forest-labs/flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy) | black-forest-labs | 5,634 | 1,065,407 |
| [ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) | ideogram-ai | 1,631 | 550,095 |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 1,390 | 14,596 |
| [apple/FLiTo](https://huggingface.co/apple/FLiTo) | apple | 914 | 75,403 |
| [naklecha/caramel-2](https://huggingface.co/naklecha/caramel-2) | naklecha | 476 | 8,044 |
| [Comfy-Org/Comfy-Tatami](https://huggingface.co/Comfy-Org/Comfy-Tatami) | Comfy-Org | 372 | 670,630 |
| [DataifyResearch/Minimax-h3_Singularity_V3](https://huggingface.co/DataifyResearch/Minimax-h3_Singularity_V3) | DataifyResearch | 313 | 471,075 |

**说明：**
- **LTX-2.5** — 全榜点赞第一，支持文生视频、图生视频、视频生视频和音频视频等多向支持，下载量高，是本周视频生成最核心的发布。
- **flux-3-image-klein-comfy** — Black Forest Labs 的 Flux 3 图像编辑/生成 ComfyUI 单文件版，下载破百万。
- **Ideogram-4.6-dev-Comfy** — Ideogram 4.6 dev 的图像编辑 ComfyUI 打包版，主导工作流路径。
- **ACE-Music-V1-Flash** — 音乐/歌曲生成模型，是音频赛道头部，点赞高于下载，说明它仍处于热度榜、面向创作者扩散。
- **FLiTo** — Apple 的图像到 3D 模型（gaussian-splatting + MLX），是榜内少见的 3D 生成发布。
- **caramel-2** — MLX 上的 TTS 模型，面向本地 Apple 芯片推理。
- **Comfy-Tatami** — Comfy-Org 基于 Qwen-Image-Edit-2509 微调/打包。
- **Minimax-h3_Singularity_V3** — 参考到视频（含音视频），社区发布，下载 47 万，表现稳健。

---

### 🔧 专用模型（代码、数学、医疗、嵌入）

榜内没有完整意义上的“数学/医疗/嵌入”独立条目，最接近专用方向的是两个编码/并行类条目：

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF](https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF) | banyohavlusu23 | 677 | 849,486 |
| [HuggingFaceSwarms/SmolSwarm-9B](https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B) | HuggingFaceSwarms | 386 | 2,471 |

**说明：**
- **Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF** — 基于 Qwen4-35B-A3B 的编码蒸馏 GGUF，属于榜内唯一明确打 coding 标签的模型，下载量达 85 万。
- **SmolSwarm-9B** — 面向 swarms 场景的小参数模型，是特殊用途的探索方向。

---

### 📦 微调与量化（社区微调、GGUF、AWQ）

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,663 | 42,293,579 |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 4,803 | 17,709,500 |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,690 | 6,850,627 |
| [unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF) | unsloth | 490 | 2,878,471 |
| [AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF) | AtomicChat | 878 | 2,794,246 |
| [unsloth/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) | unsloth | 784 | 2,408,280 |
| [meta-models/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF) | meta-models | 408 | 1,389,125 |
| [jesdga/Mistral-5-Nano-Basalt](https://huggingface.co/jesdga/Mistral-5-Nano-Basalt) | jesdga | 376 | 800,162 |
| [ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF) | ISTA-DASLab | 287 | 304,744 |
| [meta-models/Muse-Glimmer-1.5-30B-NVFP4](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4) | meta-models | 301 | 22,615 |
| [nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4) | nvidia | 531 | 5,244 |
| [LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) | LoyalAI | 862 | 386,094 |

**说明：**
- **unsloth/Qwen4-35B-A3B-GGUF** — 全榜下载量第一（4,229 万），是 Qwen4 系列本地部署的事实标准分发。
- **AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF** — 无审查 GGUF，下载量达 1,771 万，说明这类社区变体已有稳定需求。
- **ISTA-DASLab/Qwen4-…-GSQ-RCO-GGUF** — 学术团队自研 GSQ+RCO 混合精度量化，下载量 685 万，已具实用影响力。
- **unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF** — 首个 NemoChonk GGUF，下载量 288 万，说明该模型已有部署需求。
- **AtomicChat/Muse-Glimmer-…-Uncensored-GGUF** 与 **unsloth/Muse-Glimmer-…-GGUF** — Muse Glimmer 的两条主流量化路径，分别对应无审查与通用用途。
- **meta-models/Muse-Glimmer-…-GGUF** — 是 Meta 官方提供的 GGUF，下载 139 万；这并非社区产出，但官方直接提供 GGUF 值得注意。
- **jesdga/Mistral-5-Nano-Basalt** — 基于 NemoChonk-Nano-95B 的量化 MoE 变体，下载 80 万。
- **ISTA-DASLab/Muse-Glimmer-…-GSQ-RCO-GGUF** — 同作者将混合精度方案复用到 Muse Glimmer，下载 30 万。
- **meta-models/Muse-Glimmer-…-NVFP4** — 官方 NVFP4 + 量化感知训练版本，下载偏少，是面向 Blackwell/低精度推理的技术探路。
- **nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4** — NVIDIA 官方 NVFP4 决策模型，8B 小模型，用 vllm 部署。
- **LoyalAI/loyal-6gb** — 6GB 级三值（ternary）模型，支持 tool-use，下载 38.6 万，是超低比特路线上的独立尝试。

---

## 三、生态信号

**模型家族格局：** Qwen4-35B-A3B 是本周绝对核心，一家基座带来榜内 6 个衍生版本、单版本下载破 4,000 万；Meta 的 Muse-Glimmer-1.5-30B 与 Mistral 的 NemoChonk 系列构成第二梯队。开源权重仍是趋势引擎——榜内几乎全部是开放可下载权重，闭源阵营只通过 ComfyUI 单文件（Flux 3、Ideogram 4.6）参与生态，并以“可用即可下载”换取分发。**量化竞赛正在升级，从概念上进一步推进：** 除 unsloth/AtomicChat 的常规 GGUF 外，ISTA-DASLab 的 GSQ-RCO 混合精度、LoyalAI 的三值方案、以及官方 NVFP4+QAT 三条路线同时在榜，说明低比特推理已从社区实验进入厂商正式发布。**微调活动**则集中在“无审查化”与“编码蒸馏”两类需求上。

---

## 四、值得探索

1. **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**（配套 [unsloth GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)）
   理由：Apache-2.0 的 MoE 基座，既是本周最高赞语言模型，也是全榜量化生态的源头；若要评估一套模型的“训练—部署”全链条，它是唯一同时具备官方基座与多种高口碑量化版本（unsloth / ISTA-DASLab / AtomicChat）的样本。

2. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**
   理由：全榜点赞第一且下载量 363 万，是当前唯一同时覆盖文生视频、图生视频、视频生视频与音视频的公开模型，对视频生成的实际能力边界（含音频）研究价值最高。

3. **[meta-models/Muse-Glimmer-1.5-30B-NVFP4](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4)**
   理由：相对于同为 Meta 官方的普通版（下载 45,627）与 NVFP4 版（下载 22,615），该条目是“厂商直接做量化感知训练 + 低精度格式”的少见公开案例，适合研究 NVFP4 在 30B 级多模态模型上的精度代价与部署收益。

---

*统计口径：Hugging Face Hub 周点赞榜 Top 30，数据截至 2026-12-23。分类按模型任务标签与标签信息归并，同一模型不重复计入。*

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*