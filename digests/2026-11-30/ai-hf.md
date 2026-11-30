# Hugging Face 热门模型日报 2026-11-30

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-11-30 23:26 UTC

---

# Hugging Face 热门模型日报（2026-11-30）

## 今日速览

今日榜单由两大头部模型领跑：Lightricks 的视频生成模型 **LTX-2.5**（14,113 赞）与 Qwen 的多模态模型 **Qwen3.8-27B**（22,140 赞）。**Inkling-2-Mini** 生态持续扩张，官方版、GGUF、量化、越狱与微调衍生版合计至少 7 个条目上榜，呈现明显的“基座-衍生”扩散。视频与多模态生成类模型表现强势，LTX-2.5、MAGI-2-preview 与多家图像模型共同占据榜单前列。社区量化与微调依旧活跃，prism-ml 的三值 2-bit GGUF 单周下载已达 659,285。此外，头部实验室也没有停止发布：DeepSeek、百度、Meta 与 Apple 均有新模型入榜。

---

## 热门模型

### 🧠 语言模型（LLM、对话模型、指令微调）

- **Qwen/Qwen3.8-27B** — https://huggingface.co/Qwen/Qwen3.8-27B
  Qwen ｜ 点赞 22,140 ｜ 下载 5,121,847
  Qwen 最新多模态对话基座（image-text-to-text），本周点赞第一，是整份榜单的关注度中心。

- **deepseek-ai/DeepSeek-V4.1-Flash-1017** — https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017
  deepseek-ai ｜ 点赞 6,991 ｜ 下载 553,882
  DeepSeek V4.1 系列 Flash 版本，兼顾文本与图像理解，是开源侧最强的竞品之一。

- **SulphurAI/Sulphur-3** — https://huggingface.co/SulphurAI/Sulphur-3
  SulphurAI ｜ 点赞 1,575 ｜ 下载 966,925
  基于 MiniMax-H3 微调的高下载量模型，下载量远超点赞，说明实际部署需求旺盛。

- **baidu/ERNIE-5.5-Flash-Preview** — https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview
  baidu ｜ 点赞 508 ｜ 下载 5,959
  百度 ERNIE 5.5 的 MoE 架构预览版（ernie5_5_moe），刚刚放出，评价仍在形成中。

- **XingChen-AGI/Xing4.1-Preview-NVFP4** — https://huggingface.co/XingChen-AGI/Xing4.1-Preview-NVFP4
  XingChen-AGI ｜ 点赞 268 ｜ 下载 1,592
  Xing4.1 的 NVFP4 低精度发布版，反映 FP4 格式正在成为新模型的一等发布形态。

- **KRAFTON/Raon-1-mini** — https://huggingface.co/KRAFTON/Raon-1-mini
  KRAFTON ｜ 点赞 285 ｜ 下载 2,593
  游戏公司 KRAFTON 的小型自研语言模型，属于新进入者的早期试验。

- **inclusionAI/Ling-3.2-air** — https://huggingface.co/inclusionAI/Ling-3.2-air
  inclusionAI ｜ 点赞 390 ｜ 下载 3,411
  Ling 系列轻量 MoE 视觉语言模型（bailing_moe_v3_vl，MIT 许可），带评测结果。

### 🎨 多模态与生成（图像、视频、音频、文本到X）

- **Lightricks/LTX-2.5** — https://huggingface.co/Lightricks/LTX-2.5
  Lightricks ｜ 点赞 14,113 ｜ 下载 3,074,880
  覆盖图生视频、文生视频与视频生视频的全能视频生成模型，本周点赞第二、下载极高，是本周最强的生成模型发布。

- **thinkingmachines/Inkling-2-Mini** — https://huggingface.co/thinkingmachines/Inkling-2-Mini
  thinkingmachines ｜ 点赞 6,937 ｜ 下载 241,735
  Inkling-2 系列的官方多模态对话基座，本轮衍生生态的源头。

- **facebook/sam3** — https://huggingface.co/facebook/sam3
  facebook ｜ 点赞 8,619 ｜ 下载 1,651,746
  Meta 的 SAM3 分割模型，支持视频场景，是分割基础模型的重要更新。

- **black-forest-labs/flux-3-image-klein-comfy** — https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy
  black-forest-labs ｜ 点赞 4,988 ｜ 下载 811,799
  FLUX 3 的 ComfyUI 单文件版本，主打图像编辑，对创作者非常友好。

- **facebook/sam-3d-body-dinov3** — https://huggingface.co/facebook/sam-3d-body-dinov3
  facebook ｜ 点赞 2,381 ｜ 下载 23,083
  SAM 3D Body，面向三维人体网格恢复与姿态估计。

- **higurashi-ai/Haru-4B** — https://huggingface.co/higurashi-ai/Haru-4B
  higurashi-ai ｜ 点赞 1,268 ｜ 下载 12,732
  4B 规模的全双工语音到语音模型，是全双工对话方向的新成员。

- **inworld/voice-isolator** — https://huggingface.co/inworld/voice-isolator
  inworld ｜ 点赞 1,124 ｜ 下载 28,393
  语音隔离/降噪模型，属于实用的音频增强工具。

- **apple/DepthPro2** — https://huggingface.co/apple/DepthPro2
  apple ｜ 点赞 1,462 ｜ 下载 0
  Apple 的单目与视频度量深度估计模型，下载量仍为 0，说明刚刚上线，值得关注后续表现。

- **kandinskylab/Kandinsky-ImageSR-2.0** — https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0
  kandinskylab ｜ 点赞 509 ｜ 下载 2,958
  Kandinsky 系列图像超分模型。

- **nvidia/Nemotron-Labs-Image-30B-A3B** — https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B
  nvidia ｜ 点赞 509 ｜ 下载 2,688
  NVIDIA 的 30B-A3B MoE 图像模型（标签为 text-to-image / text-generation）。

- **sand-ai/MAGI-2-preview** — https://huggingface.co/sand-ai/MAGI-2-preview
  sand-ai ｜ 点赞 501 ｜ 下载 0
  支持文本图像到视频乃至音频视频联合生成的预览模型，下载量为 0，说明属于首批曝光阶段。

- **inclusionAI/Ming-Image-0.2-Design** — https://huggingface.co/inclusionAI/Ming-Image-0.2-Design
  inclusionAI ｜ 点赞 344 ｜ 下载 1,300
  Ming 系列面向设计场景的文生图模型。

### 🔧 专用模型（代码、数学、医疗、嵌入）

- **llamaindex/OCRia-nano-1** — https://huggingface.co/llamaindex/OCRia-nano-1
  llamaindex ｜ 点赞 503 ｜ 下载 14,857
  轻量 ONNX OCR 模型，输出 PDF 到 Markdown，面向文档解析流水线。

- **mistralai/Mistral-Multimodal-Embed-1B** — https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B
  mistralai ｜ 点赞 93 ｜ 下载 28
  Mistral 的多模态嵌入模型，主打视频-文本检索，是本周唯一的嵌入类新品。

- **ibm-granite/granite-docling-v2-2b** — https://huggingface.co/ibm-granite/granite-docling-v2-2b
  ibm-granite ｜ 点赞 104 ｜ 下载 4
  IBM Granite Docling 文档理解 2B 版本，刚刚发布。

### 📦 微调与量化（社区微调、GGUF、AWQ）

> 本条目的“量化与微调”部分包含大量 Inkling-2-Mini 与 Qwen3.8-27B 的衍生版本。

- **unsloth/Inkling-2-Mini-GGUF** — https://huggingface.co/unsloth/Inkling-2-Mini-GGUF
  unsloth ｜ 点赞 1,821 ｜ 下载 4,246,128
  Inkling-2-Mini 的官方风格 GGUF（MoE），下载量远超原版，是本地部署首选。

- **AtomicChat/Inkling-2-Mini-Uncensored-GGUF** — https://huggingface.co/AtomicChat/Inkling-2-Mini-Uncensored-GGUF
  AtomicChat ｜ 点赞 1,210 ｜ 下载 1,626,620
  去审查 LoRA + GGUF 版本，下载量可观。

- **prism-ml/Ternary-Bonsai-2.5-27B-GGUF** — https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF
  prism-ml ｜ 点赞 998 ｜ 下载 659,285
  三值 2-bit 量化 27B 模型，为极端低比特推理提供范例。

- **ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF** — https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF
  ISTA-DASLab ｜ 点赞 486 ｜ 下载 171,591
  采用 GSQ 与 RCO 混合精度量化的学术版 GGUF。

- **orcarouter/Inkling-2-Mini-abliterated-GGUF** — https://huggingface.co/orcarouter/Inkling-2-Mini-abliterated-GGUF
  orcarouter ｜ 点赞 462 ｜ 下载 27,883
  abliterated（去拒绝）量化版。

- **strata-engine/Inkling-2-Mini-Strata** — https://huggingface.co/strata-engine/Inkling-2-Mini-Strata
  strata-engine ｜ 点赞 416 ｜ 下载 5,939
  Strata 版 MoE 量化变体。

- **nari-labs/Qwen3.8-27B-NariQ-GGUF** — https://huggingface.co/nari-labs/Qwen3.8-27B-NariQ-GGUF
  nari-labs ｜ 点赞 350 ｜ 下载 53,903
  Qwen3.8-27B 的 NariQ GGUF 量化，面向编码 Agent 场景。

- **DavidAU/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF** — https://huggingface.co/DavidAU/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF
  DavidAU ｜ 点赞 4,594 ｜ 下载 1,982,763
  名字极长，集成了 MTP、Heretic、Uncensored 等特性的社区重型微调 GGUF，下载量近 200 万，是社区微调热度的典型代表。

---

## 生态信号

本周生态由两大基座主导。**Inkling-2-Mini** 通过官方、unsloth GGUF、学术量化和越狱微调形成了一个完整的衍生谱系，其中下载量最高的条目接近 425 万；**Qwen3.8-27B** 则凭借极高的点赞数，加上 NariQ 与 DavidAU 等衍生版本，稳居多模态基座首位。开源权重依然占据绝对主导：Meta、Apple、NVIDIA、Lightricks 与 DeepSeek 均直接放出权重或单文件。量化活动明显向低比特与格式创新倾斜——三值 2-bit、NVFP4、GSQ/RCO 混合精度同台出现，反映出本地推理对极致压缩的需求。微调侧以去审查（uncensored/abliterated）和功能叠加为主，说明社区在模型能力之上追求可控性与个性化。

## 值得探索

1. **Lightricks/LTX-2.5**（https://huggingface.co/Lightricks/LTX-2.5）— 本周综合表现最强的生成模型，单模型覆盖图生视频、文生视频与视频生视频，下载量超过 300 万，是研究视频生成与用于实际生产管线的首选。

2. **prism-ml/Ternary-Bonsai-2.5-27B-GGUF**（https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF）— 三值 2-bit 量化的 27B 模型，是研究极端低比特推理质量边界的重要样本，下载量已达 65 万，说明需求真实存在。

3. **apple/DepthPro2**（https://huggingface.co/apple/DepthPro2）— 下载量为 0，说明刚刚上线，但支持单目与视频度量深度估计，适合作为三维与视频理解研究的新起点，值得提前评估。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*