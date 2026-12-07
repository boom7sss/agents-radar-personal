# Hugging Face 热门模型日报 2026-12-07

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-07 23:50 UTC

---

# Hugging Face 热门模型日报（2026-12-07）

## 今日速览

Lightricks 的 **LTX-2.5** 以 14,636 点赞大幅领先榜单，视频生成仍是热度最高的方向。榜单中超过三分之一的模型来自 **Qwen4-35B-A3B** 家族的各种变体（GGUF、FP8、uncensored、量化），该家族生态扩散极为活跃。**Inkling-2-Mini**、**Ergo**、**Unlimited-SVG** 三个新模型获得高关注，前者点赞数突破 4,500。量化侧出现 **Ternary-Bonsai-2.5-27B-GGUF** 的 2-bit 三值方案，以及 ISTA-DASLab 的混合精度 GSQ-RCO 量化，显示低比特方向在持续探索。谷歌同期发布 cellgemma、medgemma 多个垂直领域 Gemma4 模型。

---

## 热门模型

### 🧠 语言模型

- **[Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)** — Amazon-FMR ｜ 2,657 赞 ｜ 27,306 下载
  亚马逊发布的对话式文本生成模型，上线即获高赞，属新晋厂商入场的信号。

- **[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)** — thinkingmachines ｜ 4,590 赞 ｜ 368,402 下载
  基于 inkling2_loop 架构的对话多模态小模型，点赞量居榜单第二，是本期最受关注的新模型之一。

- **[openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)** — openbmb ｜ 976 赞 ｜ 16,940 下载
  MiniCPM 第五代 MoE 文本模型，15B 总参/2.5B 激活的稀疏设计延续小激活路线。

- **[black-forest-labs/flung-8b](https://huggingface.co/black-forest-labs/flung-8b)** — black-forest-labs ｜ 342 赞 ｜ 2,217 下载
  BFL 首个标注为文本生成/feature-extraction 的 flung 架构模型，代表该团队向语言模型方向延伸。

### 🎨 多模态与生成

- **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — Lightricks ｜ 14,636 赞 ｜ 3,164,041 下载
  支持图/文/视频到视频的扩散视频生成模型，点赞与下载双榜第一，为本周最大热点。

- **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)** — Qwen ｜ 6,446 赞 ｜ 133,411 下载
  Qwen4 系列 MoE 多模态基础模型（Apache-2.0），是本期众多衍生模型的核心底座。

- **[baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG)** — baidu ｜ 2,717 赞 ｜ 28,491 下载
  基于 deepseek_vl_v2 的百度多模态模型，面向 SVG/图像理解生成，高赞显示关注度。

- **[kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)** — kandinskylab ｜ 1,223 赞 ｜ 10,616 下载
  基于 diffusers 的图像超分辨率模型，实用的图像修复方向获稳定点赞。

- **[google/medgemma-2-E4B-it](https://huggingface.co/google/medgemma-2-E4B-it)** — google ｜ 414 赞 ｜ 5,849 下载
  Gemma4 医疗多模态模型（any-to-any），与同系列 26B 版共同发布。

- **[google/medgemma-2-26B-A4B-it](https://huggingface.co/google/medgemma-2-26B-A4B-it)** — google ｜ 564 赞 ｜ 6,562 下载
  同系列更大规模的 MoE 医疗多模态版本，26B 总参/4B 激活。

- **[LumineResearch/Lumine2](https://huggingface.co/LumineResearch/Lumine2)** — LumineResearch ｜ 573 赞 ｜ 4,014 下载
  基于 qwen3_5 的游戏智能体通用模型（键鼠操作），agent 方向的新尝试。

- **[ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b)** — ibm-granite ｜ 764 赞 ｜ 15,436 下载
  IBM 文档理解多模态模型第二代，面向文档解析场景。

- **[Cactus-Compute/mirage](https://huggingface.co/Cactus-Compute/mirage)** — Cactus-Compute ｜ 517 赞 ｜ 117,007 下载
  支持零样本目标检测的图生文模型，下载量在同赞级中偏高。

- **[PaddlePaddle/PaddleOCR-VL-1.8](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8)** — PaddlePaddle ｜ 565 赞 ｜ 29,840 下载
  基于 ERNIE4.5 的 OCR 视觉语言模型，延续 PaddleOCR 系列。

### 🔧 专用模型

- **[google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b)** — google ｜ 710 赞 ｜ 16,530 下载
  面向生物学领域的 Gemma4 文本模型，垂类专用 Gemma 的又一分支。

- **[mistralai/Mistral-Multimodal-Embed-1B](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B)** — mistralai ｜ 780 赞 ｜ 8,338 下载
  Mistral 的对比学习多模态嵌入模型，主打视频-文本检索。

- **[CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)** — CohereLabs ｜ 188 赞 ｜ 10 下载
  Cohere 新版语音识别模型，刚发布下载量极低，属早期观察对象。

- **[black-forest-labs/flung-8b](https://huggingface.co/black-forest-labs/flung-8b)** — 见语言模型分类（兼具 feature-extraction 用途）。

### 📦 微调与量化

- **[unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)** — unsloth ｜ 2,452 赞 ｜ 14,430,809 下载
  Qwen4 大模型的 unsloth GGUF 版，下载量断层第一（超 1400 万），是本地部署主力。

- **[prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF)** — prism-ml ｜ 1,399 赞 ｜ 1,205,913 下载
  2-bit 三值量化模型，低比特路线的高热度代表。

- **[AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF)** — AtomicChat ｜ 1,421 赞 ｜ 3,389,710 下载
  去审查版 Qwen4 GGUF，下载量超 330 万，uncensored 需求的典型反映。

- **[ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)** — ISTA-DASLab ｜ 840 赞 ｜ 491,350 下载
  学术团队提出的 GSQ-RCO 混合精度量化方案，值得量化研究者关注。

- **[orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF)** — orcarouter ｜ 875 赞 ｜ 260,664 下载
  abliterated 去除拒绝行为的 GGUF 版本，面向本地运行。

- **[Qwen/Qwen4-35B-A3B-FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8)** — Qwen ｜ 655 赞 ｜ 91,155 下载
  官方 FP8 量化版，与 GGUF 社区版形成互补的部署方案。

- **[strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata)** — strata-engine ｜ 547 赞 ｜ 831,680 下载
  Strata 引擎的 MoE GGUF 优化版本，下载量可观。

- **[SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF)** — SC117 ｜ 372 赞 ｜ 1,578,002 下载
  abliterated + UD 量化的 GGUF，下载超 157 万。

- **[OpenUncensored/Qwen4-35B-A3B-Uncensored](https://huggingface.co/OpenUncensored/Qwen4-35B-A3B-Uncensored)** — OpenUncensored ｜ 452 赞 ｜ 6,679 下载
  去审查版原始权重（非 GGUF），下载较少。

- **[OBLITERATUS/Qwen4-35B-A3B-OBLITERATED](https://huggingface.co/OBLITERATUS/Qwen4-35B-A3B-OBLITERATED)** — OBLITERATUS ｜ 447 赞 ｜ 119,254 下载
  另一去审查变体，同时提供 safetensors 与 gguf。

- **[sliderforthewin/Looped-Qwen4-35B-A3B](https://huggingface.co/sliderforthewin/Looped-Qwen4-35B-A3B)** — sliderforthewin ｜ 314 赞 ｜ 0 下载
  循环 Transformer / 递归深度实验性改造，无下载但获关注，偏研究性质。

- **[alesha-pro/Looped-Qwen3.8-Flash-Next](https://huggingface.co/alesha-pro/Looped-Qwen3.8-Flash-Next)** — alesha-pro ｜ 424 赞 ｜ 0 下载
  基于 vllm/strata/cuda 的循环 Transformer 实验模型，同样属研究预览。

- **[poseljacob/Inkling-2-Mini-tweet-v5](https://huggingface.co/poseljacob/Inkling-2-Mini-tweet-v5)** — poseljacob ｜ 610 赞 ｜ 0 下载
  基于 Inkling-2-Mini 的 LoRA（Twitter/ai-detection 用途），社区微调小实验。

---

## 生态信号

**Qwen4-35B-A3B 家族主导扩散**：全榜约 1/3 模型是其衍生（官方 FP8、unsloth GGUF、多个 uncensored/abliterated/量化变体），单一基座产生如此密集的社区改写，说明其已成为本地部署的事实标准之一。**新势力入场**：亚马逊的 Ergo、thinkingmachines 的 Inkling-2-Mini、百度的 Unlimited-SVG 均以高赞亮相，非传统大厂格局在松动。**开源权重持续扩张**：谷歌把 Gemma4 推向生物（cellgemma）、医疗（medgemma）等垂类，Mistral 补齐多模态嵌入；闭源模型未在榜上出现。**量化活跃度高**：除 GGUF 生态外，2-bit 三值（Ternary-Bonsai）与混合精度（GSQ-RCO）并行探索，uncensored/abliterated 变体下载量普遍高于其原版点赞所暗示的水平，反映真实本地需求。

---

## 值得探索

1. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — 榜单绝对热点，支持四种视频任务，下载超 316 万，是判断当前视频生成能力边界的首选。
2. **[ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)** — 学术团队的混合精度量化方法，对研究低比特部署质量与精度权衡很有参考价值。
3. **[prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF)** — 2-bit 三值量化在 27B 规模上的实践，下载破 120 万，适合评估极端压缩的可用性。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*