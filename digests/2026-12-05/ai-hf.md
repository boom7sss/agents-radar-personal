# Hugging Face 热门模型日报 2026-12-05

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-05 14:11 UTC

---

# Hugging Face 热门模型日报（2026-12-05）

## 今日速览

Qwen 家族势头依然强劲：Qwen3.8-27B 以 21,000 周点赞大幅领跑，Qwen4-35B-A3B 及其多个衍生版本同时上榜。视频生成模型 Lightricks/LTX-2.5 以 14,251 点赞、超 300 万下载成为最受关注的生成模型。Inkling-2-Mini 生态也在快速扩散：原模型、GGUF 量化版和社区微调版本同时出现。量化方面，unsloth 的 GGUF 版本下载量达数百万，三值（ternary）2-bit 等低比特方案也在继续扩展。此外还有医学、3D 人体重建、语音全双工等专用模型上榜。

---

## 热门模型

### 🧠 语言模型（LLM、对话模型、指令微调）

| 模型 | 作者 | 点赞 | 下载 | 说明 |
|---|---|---|---|---|
| [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Qwen | 21,000 | 4,375,122 | Qwen 最新 27B 多模态对话模型，是本周点赞与下载双高的绝对头部。 |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 3,971 | 335,645 | 基于 inkling2_loop 架构的小型对话模型，因轻量与对话能力受到关注。 |
| [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo) | Amazon-FMR | 2,305 | 20,274 | 亚马逊发布的对话式文本生成模型，是新进入榜单的厂商模型。 |
| [openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) | openbmb | 694 | 6,248 | MiniCPM5 系列的 MoE 文本生成模型（15B 总参数、2.5B 激活）。 |
| [higurashi-ai/Haru-4B](https://huggingface.co/higurashi-ai/Haru-4B) | higurashi-ai | 1,267 | 15,964 | 主打全双工语音到语音交互的 4B 模型，是罕见的对话语音方向。 |

### 🎨 多模态与生成（图像、视频、音频、文本到X）

| 模型 | 作者 | 点赞 | 下载 | 说明 |
|---|---|---|---|---|
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 14,251 | 3,112,413 | 支持图生视频、文生视频、视频生视频的扩散模型，是本周生成类模型中最热门的。 |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 4,828 | 63,617 | Qwen4 的 35B MoE（A3B）多模态模型，Apache-2.0 许可，是本周生态的核心基座。 |
| [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) | baidu | 1,872 | 24,016 | 百度的 SVG 生成/特征提取模型（deepseek_vl_v2 架构）。 |
| [facebook/sam-3d-body-dinov3](https://huggingface.co/facebook/sam-3d-body-dinov3) | facebook | 2,427 | 26,599 | 用于 3D 人体网格恢复与姿态估计的 SAM-3D 模型。 |
| [kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) | kandinskylab | 742 | 9,381 | Kandinsky 系列的图像超分辨率（图生图）扩散模型。 |
| [google/medgemma-2-26B-A4B-it](https://huggingface.co/google/medgemma-2-26B-A4B-it) | google | 315 | 3,509 | 医学多模态指令模型（Gemma4，26B-A4B MoE）。 |
| [google/medgemma-2-E4B-it](https://huggingface.co/google/medgemma-2-E4B-it) | google | 209 | 3,193 | 医学 any-to-any 小模型，与 26B 版本形成尺寸梯度。 |
| [LumineResearch/Lumine2](https://huggingface.co/LumineResearch/Lumine2) | LumineResearch | 385 | 2,641 | 基于 qwen3_5 的通用游戏/键鼠智能体模型。 |
| [black-forest-labs/flung-8b](https://huggingface.co/black-forest-labs/flung-8b) | black-forest-labs | 167 | 621 | BFL 的 8B 语言流（language-flow）特征提取模型，发布初期热度较低。 |

### 🔧 专用模型（代码、数学、医疗、嵌入）

| 模型 | 作者 | 点赞 | 下载 | 说明 |
|---|---|---|---|---|
| [ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b) | ibm-granite | 525 | 10,472 | IBM 的文档理解多模态模型（granite_docling 架构）。 |
| [google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b) | google | 538 | 12,619 | 面向生物学的 Gemma4 文本模型（cellgemma）。 |
| [mistralai/Mistral-Multimodal-Embed-1B](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B) | mistralai | 515 | 6,779 | Mistral 的 1B 多模态嵌入模型，支持视频-文本检索。 |
| [PaddlePaddle/PaddleOCR-VL-1.8](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8) | PaddlePaddle | 440 | 17,005 | 百度飞桨的 OCR 视觉语言模型（ERNIE4.5 基础）。 |

### 📦 微调与量化（社区微调、GGUF、AWQ）

| 模型 | 作者 | 点赞 | 下载 | 说明 |
|---|---|---|---|---|
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 1,641 | 7,423,061 | Qwen4-35B-A3B 的 GGUF 量化版，本周下载量最高的模型。 |
| [unsloth/Inkling-2-Mini-GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF) | unsloth | 1,937 | 5,779,462 | Inkling-2-Mini 的 GGUF 版，同样获得数百万级下载。 |
| [SulphurAI/Sulphur-3](https://huggingface.co/SulphurAI/Sulphur-3) | SulphurAI | 1,456 | 1,258,350 | 基于 MiniMax-H3 的微调模型（license: other）。 |
| [prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF) | prism-ml | 1,261 | 1,100,607 | 三值 2-bit 量化模型（llama.cpp/GGUF），属于极低比特方案。 |
| [ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF) | ISTA-DASLab | 578 | 320,847 | Inkling-2-Mini 的混合精度 GSQ/RCO 量化 GGUF 版本。 |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 494 | 472,538 | Qwen4-35B-A3B 的 abliteration 去审查 GGUF 版。 |
| [Qwen/Qwen4-35B-A3B-FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) | Qwen | 471 | 36,015 | 官方 FP8 量化版，方便部署的基座变体。 |
| [orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF) | orcarouter | 347 | 188,804 | 面向本地部署的 abliterated GGUF 版本。 |
| [OpenUncensored/Qwen4-35B-A3B-Uncensored](https://huggingface.co/OpenUncensored/Qwen4-35B-A3B-Uncensored) | OpenUncensored | 240 | 3,018 | Qwen4-35B-A3B 的去审查全精度版本。 |
| [strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) | strata-engine | 109 | 273,879 | Qwen4 的 Strata 推理/量化变体（GGUF、MoE）。 |

---

*以下两个模型的下载量为 0 或任务标签缺失，因此单独列出以便参考：*

| 模型 | 作者 | 点赞 | 下载 | 说明 |
|---|---|---|---|---|
| [poseljacob/Inkling-2-Mini-tweet-v5](https://huggingface.co/poseljacob/Inkling-2-Mini-tweet-v5) | poseljacob | 403 | 0 | 基于 Inkling-2-Mini 的 LoRA，面向推文与 AI 检测场景，尚无下载。 |
| [alesha-pro/Looped-Qwen3.8-Flash-Next](https://huggingface.co/alesha-pro/Looped-Qwen3.8-Flash-Next) | alesha-pro | 319 | 0 | 循环 Transformer（looped-transformer）实验模型，暂无下载。 |

---

## 生态信号

本周生态由 Qwen 主导：Qwen3.8-27B 拿下点赞榜首，Qwen4-35B-A3B 则衍生出 FP8、Strata、多个 GGUF 量化版和去审查版本，形成从基座到社区微调的完整链条。Inkling-2-Mini 是另一条正在扩散的分支，原模型加上 GGUF 量化版与微调版本同时上榜。生成侧，LTX-2.5 的视频生成获得极高的下载量，说明开源视频模型需求旺盛。量化活动极为活跃：unsloth 的两个 GGUF 版本下载量达数百万，三值 2-bit、GSQ/RCO 混合精度等低比特方案也在拓展，去审查（uncensored/abliterated）变体集中出现。整体看，开源权重仍是热点主体；闭源厂商则通过 Amazon-FMR、black-forest-labs 等名义发布可下载模型参与竞争。

## 值得探索

1. **[Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B)** — 点赞 21,000、下载 437 万，生态热度最高，适合作为多模态应用的主力基座。
2. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — 支持文生视频、图生视频、视频生视频三种模式，下载量超 300 万，是研究开源视频生成的重点对象。
3. **[prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF)** — 三值 2-bit 量化且下载量已破百万，是观察极低比特推理可行性的代表样本。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*