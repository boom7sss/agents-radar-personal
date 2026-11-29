# Hugging Face 热门模型日报 2026-11-29

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-11-29 18:43 UTC

---

# Hugging Face 热门模型日报（2026-11-29）

## 今日速览

今日榜单由两大模型家族主导：**Inkling-2-Mini** 相关衍生版本占据近三分之一席位（原始版、GGUF、无审查版、量化版、Strata 变体等），生态扩散极其迅猛；**Qwen3.8-27B** 以 22,037 点赞登顶人气榜，并催生多个社区微调版本。视频生成成为最大单一热点：Lightricks 的 **LTX-2.5** 以 13,938 点赞、超 306 万下载位居榜首之一，配合 flux-3、MAGI-2 构成视频/图像生成强力阵容。苹果 **DepthPro2** 与 Meta **SAM 系列**（sam3、sam-3d-body）延续视觉基础模型热度。量化与无审查微调活动持续活跃，GGUF 成为衍生模型的标准分发格式。

---

## 热门模型

### 🧠 语言模型（LLM、对话、指令微调）

- **[Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B)** — Qwen｜点赞 22,037｜下载 5,507,087
  通义千问最新 27B 多模态对话模型，以全榜最高点赞与最高下载量成为今日绝对焦点，并衍生出多个社区版本。

- **[deepseek-ai/DeepSeek-V4.1-Flash-1017](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017)** — deepseek-ai｜点赞 6,897｜下载 553,656
  DeepSeek V4.1 的 Flash 版本，兼做文本与图文对话，续写 DeepSeek 在开源 LLM 榜单的高热度。

- **[ai-sage/GigaChat4-708B-A41B](https://huggingface.co/ai-sage/GigaChat4-708B-A41B)** — ai-sage｜点赞 152｜下载 889
  GigaChat4 超大 MoE 指令模型（708B 总参/41B 激活，FP8），代表大参数开源 MoE 的持续推进。

- **[KRAFTON/Raon-1-mini](https://huggingface.co/KRAFTON/Raon-1-mini)** — KRAFTON｜点赞 233｜下载 2,243
  KRAFTON 推出的轻量文本生成模型，属新入场机构的试探性发布。

- **[Aleph-Alpha/Kolibri-1.1](https://huggingface.co/Aleph-Alpha/Kolibri-1.1)** — Aleph-Alpha｜点赞 240｜下载 2,357
  面向 vLLM 部署的推理/MoE 模型，主打推理能力。

- **[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)** — thinkingmachines｜点赞 6,707｜下载 211,843
  Inkling-2 家族原始多模态对话模型，今日衍生生态的源头，高点赞反映社区高度关注。

- **[SulphurAI/Sulphur-3](https://huggingface.co/SulphurAI/Sulphur-3)** — SulphurAI｜点赞 1,488｜下载 888,085
  基于 MiniMax-H3 微调的模型，下载量显著，显示社区对 MiniMax 系权重改造的兴趣。

- **[inclusionAI/Ling-3.2-air](https://huggingface.co/inclusionAI/Ling-3.2-air)** — inclusionAI｜点赞 339｜下载 3,077
  基于 bailing_moe_v3_vl 的 MoE 视觉语言模型，附评测结果，MIT 许可利于采用。

- **[strata-engine/Inkling-2-Mini-Strata](https://huggingface.co/strata-engine/Inkling-2-Mini-Strata)** — strata-engine｜点赞 363｜下载 5,571
  Inkling-2-Mini 的 Strata 量化改造版，MoE 结构，扩展家族分发形态。

---

### 🎨 多模态与生成（图像、视频、音频、文本到 X）

- **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — Lightricks｜点赞 13,938｜下载 3,063,511
  支持图生视频、文生视频、视频生视频的扩散模型，全榜点赞第一，视频生成赛道最强信号。

- **[facebook/sam3](https://huggingface.co/facebook/sam3)** — facebook｜点赞 8,482｜下载 1,675,720
  Meta SAM3 分割/掩码生成模型，支持视频特征提取，视觉基础模型标杆。

- **[black-forest-labs/flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy)** — black-forest-labs｜点赞 4,881｜下载 827,872
  FLUX 3 系列、面向 ComfyUI 的单文件图像生成/编辑模型，出图生态核心。

- **[facebook/sam-3d-body-dinov3](https://huggingface.co/facebook/sam-3d-body-dinov3)** — facebook｜点赞 2,260｜下载 22,652
  3D 人体网格恢复与姿态估计模型，DINOv3 骨干，3D 视觉新方向。

- **[unsloth/Inkling-2-Mini-GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF)** — unsloth｜点赞 1,726｜下载 3,926,671
  Inkling-2-Mini 的 GGUF 版本，全榜下载量最高（近 393 万），本地多模态推理首选。

- **[apple/DepthPro2](https://huggingface.co/apple/DepthPro2)** — apple｜点赞 1,405｜下载 0
  单目/视频度量深度估计模型，刚发布尚无下载但已获高关注，值得跟踪。

- **[higurashi-ai/Haru-4B](https://huggingface.co/higurashi-ai/Haru-4B)** — higurashi-ai｜点赞 1,191｜下载 11,803
  全双工语音到语音模型，实时口语交互方向。

- **[inworld/voice-isolator](https://huggingface.co/inworld/voice-isolator)** — inworld｜点赞 1,063｜下载 25,148
  语音隔离/降噪增强模型，语音处理实用工具型发布。

- **[sand-ai/MAGI-2-preview](https://huggingface.co/sand-ai/MAGI-2-preview)** — sand-ai｜点赞 430｜下载 0
  支持图文到视频、甚至文本到音视频的预览模型，尚无下载，属前沿尝鲜。

- **[inclusionAI/Ming-Image-0.2-Design](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design)** — inclusionAI｜点赞 257｜下载 923
  基于 bailingmm_moe_v2_lite 的文生图模型，主打设计场景。

- **[kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)** — kandinskylab｜点赞 354｜下载 1,744
  Kandinsky 系列图像超分模型，图像到图像复原方向。

- **[nvidia/Nemotron-Labs-Image-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B)** — nvidia｜点赞 409｜下载 2,331
  NVIDIA Nemotron 系 MoE 图像模型（30B 总参/3B 激活），大厂视觉生成布局。

---

### 🔧 专用模型（OCR、语音、深度、分割等）

- **[llamaindex/OCRia-nano-1](https://huggingface.co/llamaindex/OCRia-nano-1)** — llamaindex｜点赞 427｜下载 12,632
  基于 ONNX 的 OCR/PDF 转 Markdown 轻量模型（liteparse），文档解析实用工具。

- **[ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF)** — ISTA-DASLab｜点赞 392｜下载 139,677
  采用 GSQ/RCO 混合精度量化的研究型 GGUF，偏量化方法学研究。

- **[nari-labs/Qwen3.8-27B-NariQ-GGUF](https://huggingface.co/nari-labs/Qwen3.8-27B-NariQ-GGUF)** — nari-labs｜点赞 293｜下载 43,939
  Qwen3.8 的 NariQ 量化版，面向编码代理场景。

---

### 📦 微调与量化（社区微调、GGUF、无审查）

- **[DavidAU/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF](https://huggingface.co/DavidAU/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF)** — DavidAU｜点赞 4,529｜下载 1,976,924
  Qwen3.8 的超长命名无审查编码微调 GGUF，下载近 200 万，社区定制热情极高。

- **[AtomicChat/Inkling-2-Mini-Uncensored-GGUF](https://huggingface.co/AtomicChat/Inkling-2-Mini-Uncensored-GGUF)** — AtomicChat｜点赞 1,127｜下载 1,470,331
  以 LoRA 去除审查的 Inkling-2-Mini GGUF 版，下载量逾 147 万。

- **[chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized](https://huggingface.co/chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized)** — chatrlabs｜点赞 1,119｜下载 677,672
  Qwen-Image-2.1 无审查全量化图像生成版，图像侧社区改造代表。

- **[prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF)** — prism-ml｜点赞 820｜下载 554,366
  三值（2-bit）量化 27B 模型，极限压缩路线，下载量可观。

- **[orcarouter/Inkling-2-Mini-abliterated-GGUF](https://huggingface.co/orcarouter/Inkling-2-Mini-abliterated-GGUF)** — orcarouter｜点赞 389｜下载 25,915
  Inkling-2-Mini 的 abliterated 本地化 GGUF 版本。

---

## 生态信号

**Inkling-2-Mini 家族是今日最显著现象**：原始版加五个衍生版本（GGUF、无审查、abliterated、GSQ 量化、Strata），说明一个高关注基座在数日内被社区全方位再分发，GGUF 已是事实标准分发格式。**Qwen3.8-27B** 则以最高点赞与下载形成另一强家族，衍生出量化与超长命名微调。视频生成（LTX-2.5、MAGI-2、flux-3）与大厂视觉模型（SAM3、DepthPro2、Nemotron）同台活跃，显示生成与理解双线并进。开源权重持续繁荣，微调与量化活动集中在**无审查、极限压缩（2-bit/三值）、本地部署**三条主线，闭源模型几乎未出现在榜单。

## 值得探索

1. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — 全榜点赞最高且覆盖文/图/视频全生成链路，是评估当前开源视频生成上限的首选。

2. **[Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B)** — 人气与下载双冠，多模态对话能力强，且其量化/微调生态最丰富，适合作为本地部署基线。

3. **[apple/DepthPro2](https://huggingface.co/apple/DepthPro2)** — 刚发布高赞但零下载，视频度量深度方向值得抢先研究其能力边界。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*