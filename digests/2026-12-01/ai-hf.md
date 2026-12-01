# Hugging Face 热门模型日报 2026-12-01

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-01 16:05 UTC

---

# Hugging Face 热门模型日报（2026-12-01）

## 今日速览

今日榜单由两大阵营主导：**Qwen3.8-27B** 以 22,177 点赞稳居榜首，延续了 Qwen 系列在多模态对话上的强势；**Inkling-2-Mini** 生态则出现"一模型多衍生"的盛况，GGUF、量化、无审查、微调版本占据榜单近三分之一。视频生成持续升温，Lightricks **LTX-2.5** 以 14,198 点赞、超 300 万下载成为本周最热生成模型。量化方向值得注意：prism-ml 的 **Ternary-Bonsai** 以 2-bit 三值量化拿下 79 万下载，显示端侧部署需求旺盛。

---

## 热门模型

### 🧠 语言模型

- **Qwen/Qwen3.8-27B** — https://huggingface.co/Qwen/Qwen3.8-27B
  Qwen | 点赞 22,177 | 下载 4,953,420
  多模态对话旗舰（qwen3_5 架构），本周点赞冠军，下载量近 500 万，是当前最主流的开源对话基座。

- **SulphurAI/Sulphur-3** — https://huggingface.co/SulphurAI/Sulphur-3
  SulphurAI | 点赞 1,600 | 下载 1,033,077
  基于 MiniMax-H3 的微调模型，百万级下载表明其被广泛用作下游起点。

- **KRAFTON/Raon-1-mini** — https://huggingface.co/KRAFTON/Raon-1-mini
  KRAFTON | 点赞 290 | 下载 3,077
  KRAFTON 自研 raon1_mini 文本生成模型，小体量新家族首次亮相。

- **sliderforthewin/Looped-Qwen3.8-27B** — https://huggingface.co/sliderforthewin/Looped-Qwen3.8-27B
  sliderforthewin | 点赞 112 | 下载 0
  Qwen3.8-27B 的循环 Transformer 改造版，主打 Apple Silicon（MLX）与 vLLM 双栈，属实验性架构探索。

### 🎨 多模态与生成

- **Lightricks/LTX-2.5** — https://huggingface.co/Lightricks/LTX-2.5
  Lightricks | 点赞 14,198 | 下载 3,075,785
  支持图生视频、文生视频、视频转视频的全能视频扩散模型，本周最热生成模型。

- **facebook/sam3** — https://huggingface.co/facebook/sam3
  facebook | 点赞 8,669 | 下载 1,654,405
  SAM3 分割模型，支持视频、特征提取，是视觉分割的新一代基座。

- **thinkingmachines/Inkling-2-Mini** — https://huggingface.co/thinkingmachines/Inkling-2-Mini
  thinkingmachines | 点赞 7,048 | 下载 264,829
  多模态对话模型，本周衍生生态的源头模型（inkling2_loop 架构）。

- **black-forest-labs/flux-3-image-klein-comfy** — https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy
  black-forest-labs | 点赞 5,017 | 下载 816,112
  FLUX 3 的 ComfyUI 单文件版本，主打图像生成与编辑，生态适配成熟。

- **facebook/sam-3d-body-dinov3** — https://huggingface.co/facebook/sam-3d-body-dinov3
  facebook | 点赞 2,440 | 下载 24,036
  3D 人体网格恢复与姿态估计模型，Meta 在 3D 视觉上的延伸。

- **higurashi-ai/Haru-4B** — https://huggingface.co/higurashi-ai/Haru-4B
  higurashi-ai | 点赞 1,296 | 下载 13,368
  全双工语音到语音模型，主打实时对话场景。

- **inworld/voice-isolator** — https://huggingface.co/inworld/voice-isolator
  inworld | 点赞 1,130 | 下载 32,135
  语音隔离与降噪增强模型，实用性驱动的音频工具。

- **apple/DepthPro2** — https://huggingface.co/apple/DepthPro2
  apple | 点赞 1,472 | 下载 0
  单目与视频度深估计模型（metric depth），下载为 0 但热度高，属新发布观望期。

- **baidu/Unlimited-SVG** — https://huggingface.co/baidu/Unlimited-SVG
  baidu | 点赞 583 | 下载 206
  基于 deepseek_vl_v2 的 SVG 生成模型，下载极低、热度靠点赞驱动。

- **kandinskylab/Kandinsky-ImageSR-2.0** — https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0
  kandinskylab | 点赞 554 | 下载 4,002
  Kandinsky 系列图像超分模型，diffusers 生态。

- **nvidia/Nemotron-Labs-Image-30B-A3B** — https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B
  nvidia | 点赞 529 | 下载 3,190
  NVIDIA 的实验性文生图模型（MoE 架构）。

- **sand-ai/MAGI-2-preview** — https://huggingface.co/sand-ai/MAGI-2-preview
  sand-ai | 点赞 520 | 下载 0
  图/文生视频预览版，支持音视频联合生成，尚处 preview 阶段。

- **inclusionAI/Ming-Image-0.2-Design** — https://huggingface.co/inclusionAI/Ming-Image-0.2-Design
  inclusionAI | 点赞 361 | 下载 1,623
  面向设计场景的文生图 MoE 模型。

- **Ashmotv/H3-Style-Transfer-LoRA** — https://huggingface.co/Ashmotv/H3-Style-Transfer-LoRA
  Ashmotv | 点赞 103 | 下载 8,329
  MiniMax-H3 视频风格迁移 LoRA。

- **RightNowAI/duplex-v0** — https://huggingface.co/RightNowAI/duplex-v0
  RightNowAI | 点赞 102 | 下载 68
  全双工语音推理与轮次切换模型，早期版本。

### 🔧 专用模型

- **mistralai/Mistral-Multimodal-Embed-1B** — https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B
  mistralai | 点赞 178 | 下载 932
  多模态嵌入模型，主打视频-文本检索。

- **llamaindex/OCRia-nano-1** — https://huggingface.co/llamaindex/OCRia-nano-1
  llamaindex | 点赞 519 | 下载 17,416
  基于 ONNX 的轻量 OCR 模型，输出 PDF→Markdown，RAG 场景实用。

- **ibm-granite/granite-docling-v2-2b** — https://huggingface.co/ibm-granite/granite-docling-v2-2b
  ibm-granite | 点赞 207 | 下载 602
  IBM 文档理解模型（granite_docling），面向文档解析。

### 📦 微调与量化

- **prism-ml/Ternary-Bonsai-2.5-27B-GGUF** — https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF
  prism-ml | 点赞 1,063 | 下载 793,413
  三值（2-bit）量化 27B 模型，llama.cpp 兼容，端侧极低比特部署的代表。

- **unsloth/Inkling-2-Mini-GGUF** — https://huggingface.co/unsloth/Inkling-2-Mini-GGUF
  unsloth | 点赞 1,841 | 下载 4,564,134
  Inkling-2-Mini 的 GGUF 量化版（MoE），下载量 456 万，是社区落地的主力通道。

- **AtomicChat/Inkling-2-Mini-Uncensored-GGUF** — https://huggingface.co/AtomicChat/Inkling-2-Mini-Uncensored-GGUF
  AtomicChat | 点赞 1,224 | 下载 1,758,702
  无审查 LoRA + GGUF 版本，高下载反映社区对去约束版本的需求。

- **ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF** — https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF
  ISTA-DASLab | 点赞 502 | 下载 201,798
  混合精度量化（GSQ/RCO）研究版，学术机构对量化的探索。

- **orcarouter/Inkling-2-Mini-abliterated-GGUF** — https://huggingface.co/orcarouter/Inkling-2-Mini-abliterated-GGUF
  orcarouter | 点赞 471 | 下载 30,850
  abliterated 去拒答版 GGUF，面向本地部署。

- **strata-engine/Inkling-2-Mini-Strata** — https://huggingface.co/strata-engine/Inkling-2-Mini-Strata
  strata-engine | 点赞 419 | 下载 6,428
  Inkling-2-Mini 的 MoE 量化改造版。

- **harness-hub/Inkling-2-Mini-pi-adapted** — https://huggingface.co/harness-hub/Inkling-2-Mini-pi-adapted
  harness-hub | 点赞 142 | 下载 261
  基于 async-GRPO 的 PEFT 微调版，展示强化学习微调实践。

- **poseljacob/Inkling-2-Mini-tweet-v5** — https://huggingface.co/poseljacob/Inkling-2-Mini-tweet-v5
  poseljacob | 点赞 133 | 下载 0
  LoRA 微调版，标签指向 AI 文本检测（twitter/ai-detection），零下载。

---

## 生态信号

今日最显著的信号是 **Inkling-2-Mini 的"衍生爆发"**：清单 30 个模型中有 8 个是其变体（GGUF、量化、无审查、abliterated、微调），叠加 unsloth 版 456 万下载，说明一个受欢迎的多模态基座会在数周内催生完整的部署与微调工具链。**Qwen3.8** 与 **MiniMax-H3**（经 Sulphur 微调）并行发展，形成多家族竞争格局。量化方向明显向 **极低比特** 演进——三值 2-bit 模型拿下 79 万下载，端侧部署成为刚需。开源权重在高热度模型中仍占绝对主导，未见闭源 API 类条目进入榜单；同时"去审查/abliterated"变体持续获得可观下载，反映社区对可自由微调权重的高度偏好。

---

## 值得探索

1. **thinkingmachines/Inkling-2-Mini** — https://huggingface.co/thinkingmachines/Inkling-2-Mini
   作为本周衍生生态的"母模型"，理解它是理解整个榜单后半段的钥匙；inkling2_loop 架构本身也值得研究。

2. **prism-ml/Ternary-Bonsai-2.5-27B-GGUF** — https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF
   27B 模型压到 2-bit 三值且下载近 80 万，是评估极低比特量化在真实部署中可用性的绝佳样本。

3. **llamaindex/OCRia-nano-1** — https://huggingface.co/llamaindex/OCRia-nano-1
   轻量 ONNX OCR + PDF→Markdown，下载 1.7 万且工程落地属性强，适合 RAG 文档流水线直接试用。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*