# Hugging Face 热门模型日报 2026-11-28

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-11-28 18:15 UTC

---

# Hugging Face 热门模型日报（2026-11-28）

## 今日速览

今日榜单由 Qwen3.8-27B 主导：该模型一方面位居点赞榜首位（21,967 赞），另一方面其衍生微调与量化版本数量最多，呈现出“一模型多生态”的格局。视频与图像生成领域同样活跃，Lightricks LTX-2.5 与 black-forest-labs flux-3-image-klein-comfy 分别位居点赞榜前列。量化热度集中在 Inkling-2-Mini 系列上——unsloth 的 GGUF 版本下载量达 362 万，说明社区快速跟进本地部署需求。值得注意的是，apple/DepthPro2、sand-ai/MAGI-2-preview 和 Sentinel7/h3 等模型的当前下载量仍为 0，但已经上榜，这些属于新发布、尚未铺开的模型。

---

## 热门模型

### 🧠 语言模型（LLM、对话模型、指令微调）

**Qwen/Qwen3.8-27B** — https://huggingface.co/Qwen/Qwen3.8-27B
作者 Qwen | 点赞 21,967 | 下载 5,595,700
Qwen 新一代 27B 多模态对话模型，是今日点赞与下载双高的核心模型，也是大量社区微调的底座。

**SulphurAI/Sulphur-3** — https://huggingface.co/SulphurAI/Sulphur-3
作者 SulphurAI | 点赞 1,423 | 下载 759,937
基于 MiniMax-H3 的微调模型，下载量高但任务标注缺失，属于榜单中高热度、低信息透明度的发布。

**baidu/ERNIE-5.5-Flash-Preview** — https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview
作者 baidu | 点赞 401 | 下载 3,585
百度 ERNIE 5.5 的 MoE 预览版，下载量基数低，说明刚发布、仍在观察期。

**apple/DepthPro2** — https://huggingface.co/apple/DepthPro2
作者 apple | 点赞 1,373 | 下载 0
Apple 单目/视频深度估计第二代模型，点赞快速增长但下载量仍为 0，代表新发布上榜的典型状态，可归入专用视觉模型（见下文）。

**inclusionAI/Ling-3.2-air** — https://huggingface.co/inclusionAI/Ling-3.2-air
作者 inclusionAI | 点赞 310 | 下载 2,797
MIT 许可的 MoE 视觉语言模型，带评测结果，适合作为可商用底座候选。

**ai-sage/GigaChat4-708B-A41B** — https://huggingface.co/ai-sage/GigaChat4-708B-A41B
作者 ai-sage | 点赞 129 | 下载 644
GigaChat4 超大规模 MoE（708B 总参/41B 激活）FP8 版本，代表俄语系大模型的开源权重释放。

**ai-sage/GigaChat4-37B-A4B** — https://huggingface.co/ai-sage/GigaChat4-37B-A4B
作者 ai-sage | 点赞 109 | 下载 815
同系列轻量 MoE 版本，与 708B 版同日上榜，形成大小档组合。

**KRAFTON/Raon-1-mini** — https://huggingface.co/KRAFTON/Raon-1-mini
作者 KRAFTON | 点赞 208 | 下载 1,951
KRAFTON 的小型文本生成模型，属于新入场玩家的早期发布。

**Sentinel7/h3** — https://huggingface.co/Sentinel7/h3
作者 Sentinel7 | 点赞 2,298 | 下载 0
任务未标注、下载为 0 但点赞高的神秘发布，热度可能来自话题性而非可用性。

---

### 🎨 多模态与生成（图像、视频、音频、文本到X）

**Lightricks/LTX-2.5** — https://huggingface.co/Lightricks/LTX-2.5
作者 Lightricks | 点赞 13,803 | 下载 3,088,512
支持图生视频/文生视频/视频转视频的扩散模型，是今日生成类模型中的点赞与下载双高模型。

**facebook/sam3** — https://huggingface.co/facebook/sam3
作者 facebook | 点赞 8,409 | 下载 1,710,912
SAM3 分割/掩码生成模型，支持视频场景，是视觉基础模型的高热度代表。

**black-forest-labs/flux-3-image-klein-comfy** — https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy
作者 black-forest-labs | 点赞 4,810 | 下载 830,099
FLUX 3 的图像生成/编辑单文件版，直接对接 ComfyUI，降低了使用门槛。

**facebook/sam-3d-body-dinov3** — https://huggingface.co/facebook/sam-3d-body-dinov3
作者 facebook | 点赞 2,200 | 下载 22,313
3D 人体网格恢复与姿态估计模型，Meta 在 3D 视觉方向的新发布。

**inworld/voice-isolator** — https://huggingface.co/inworld/voice-isolator
作者 inworld | 点赞 1,024 | 下载 22,810
语音分离与降噪增强模型，是音频类模型中点赞数最高的之一。

**chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized** — https://huggingface.co/chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized
作者 chatrlabs | 点赞 1,073 | 下载 636,548
Qwen-Image 2.1 的无审查量化版，同时提供 diffusers/GGUF，下载量可观。

**llamaindex/OCRia-nano-1** — https://huggingface.co/llamaindex/OCRia-nano-1
作者 llamaindex | 点赞 382 | 下载 9,982
面向 PDF/OCR 到 Markdown 的轻量 ONNX 模型，属于文档解析工具链。

**sand-ai/MAGI-2-preview** — https://huggingface.co/sand-ai/MAGI-2-preview
作者 sand-ai | 点赞 389 | 下载 0
支持文本+音频+视频联合生成的多模态预览模型，下载为 0，说明处于刚发布阶段。

**Lakonik/pi-H3** — https://huggingface.co/Lakonik/pi-H3
作者 Lakonik | 点赞 375 | 下载 110,842
基于流匹配与蒸馏的音视频生成模型，是 H3 生态向视频方向延伸的样本。

**kandinskylab/Kandinsky-ImageSR-2.0** — https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0
作者 kandinskylab | 点赞 238 | 下载 974
Kandinsky 系列图像超分辨率模型，属于垂直图像增强方向的小众发布。

**nvidia/Nemotron-Labs-Image-30B-A3B** — https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B
作者 nvidia | 点赞 356 | 下载 2,042
NVIDIA 的 30B MoE 图像生成模型，下载量低但代表厂商级图像生成布局。

---

### 🔧 专用模型（代码、数学、医疗、嵌入）

**apple/DepthPro2** — https://huggingface.co/apple/DepthPro2
作者 apple | 点赞 1,373 | 下载 0
面向单目与视频的度量深度估计专用模型，是 Apple 在深度感知方向的迭代。

（榜单中代码、数学、医疗、嵌入类模型稀少，imgs 类专用能力主要体现在 OCR 与深度估计上。）

---

### 📦 微调与量化（社区微调、GGUF、AWQ）

**unsloth/Inkling-2-Mini-GGUF** — https://huggingface.co/unsloth/Inkling-2-Mini-GGUF
作者 unsloth | 点赞 1,653 | 下载 3,621,301
Inkling-2-Mini 的 GGUF 量化版，以 362 万下载成为全榜下载量最高的模型之一，是本地部署的主力形态。

**DavidAU/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF** — https://huggingface.co/DavidAU/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF
作者 DavidAU | 点赞 4,485 | 下载 1,956,180
由 Qwen3.8-27B 多层合并/微调得到的无审查 GGUF，命名极具社区风格，下载近 200 万。

**AtomicChat/Inkling-2-Mini-Uncensored-GGUF** — https://huggingface.co/AtomicChat/Inkling-2-Mini-Uncensored-GGUF
作者 AtomicChat | 点赞 1,064 | 下载 1,297,386
Inkling-2-Mini 的 LoRA 无审查量化版，说明该系列微调生态活跃。

**harness-hub/Qwen3.8-27B-pi-adapted** — https://huggingface.co/harness-hub/Qwen3.8-27B-pi-adapted
作者 harness-hub | 点赞 1,202 | 下载 4,528
基于 GRPO/异步 GRPO 的 PEFT 适配版本，偏研究向的强化学习微调产物。

**prism-ml/Ternary-Bonsai-2.5-27B-GGUF** — https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF
作者 prism-ml | 点赞 690 | 下载 473,980
三值（2-bit）量化模型，代表极低比特量化这一技术路线的落地。

**thinkingmachines/Inkling-2-Mini** — https://huggingface.co/thinkingmachines/Inkling-2-Mini
作者 thinkingmachines | 点赞 6,560 | 下载 177,012
Inkling-2-Mini 原版多模态模型，是今日衍生量化/微调生态的源头模型。

**ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF** — https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF
作者 ISTA-DASLab | 点赞 327 | 下载 97,896
采用 GSQ/RCO 混合精度量化的学术版 GGUF，偏量化研究。

**strata-engine/Inkling-2-Mini-Strata** — https://huggingface.co/strata-engine/Inkling-2-Mini-Strata
作者 strata-engine | 点赞 322 | 下载 5,018
Inkling-2-Mini 的 MoE 量化改造版，属于新星量化方案的早期尝试。

**orcarouter/Inkling-2-Mini-abliterated-GGUF** — https://huggingface.co/orcarouter/Inkling-2-Mini-abliterated-GGUF
作者 orcarouter | 点赞 355 | 下载 22,971
Inkling-2-Mini 的 abliterated 消融审查 GGUF，面向本地使用。

**nari-labs/Qwen3.8-27B-NariQ-GGUF** — https://huggingface.co/nari-labs/Qwen3.8-27B-NariQ-GGUF
作者 nari-labs | 点赞 255 | 下载 39,569
Qwen3.8-27B 的 GGUF 量化版，标签指向 coding-agent 场景。

---

## 生态信号

今日榜单有两个明显的模型家族势头：**Qwen3.8-27B** 以原版为核心，衍生出 DavidAU 合并微调、NariQ GGUF、pi-adapted 强化学习适配等多个分支，形成完整的“原版—微调—量化”生态；**Inkling-2-Mini** 的原版加五个量化/微调变体（unsloth、AtomicChat、ISTA-DASLab、strata-engine、orcarouter）同样密集，且下载量远超原版。这显示开源权重一旦具备多模态能力，社区会迅速围绕它发展出本地部署与无审查变体。量化方面，GGUF 仍是绝对主流，三值/2-bit 与混合精度 GSQ 等极低比特方案正在崛起。值得注意的是，无审查（uncensored/abliterated）与长命名合并模型热度不减，下载量可观。闭源厂商如 Apple、NVIDIA、百度、KRAFTON 虽然发布开源权重，但多处于新上榜、下载基数低的观察阶段，开放权重与社区再分发之间的速度差依旧是生态的主要张力。

---

## 值得探索

1. **Qwen/Qwen3.8-27B**（https://huggingface.co/Qwen/Qwen3.8-27B）—— 今日生态的绝对中心，点赞与下载双高。想理解当前多模态开源模型的能力基线，或计划做微调/量化的研究者，应从这里入手，再顺藤查看 DavidAU 与 nari-labs 的衍生版本，以了解社区改造方向。

2. **unsloth/Inkling-2-Mini-GGUF**（https://huggingface.co/unsloth/Inkling-2-Mini-GGUF）—— 下载量 362 万，是榜单中本地部署最活跃的产物。适合评估“原版多模态模型经过 GGUF 量化后，在本地推理中的实际可用性”，也能作为对比 Inkling 各量化变体（三元/混合精度/消融）的基准。

3. **prism-ml/Ternary-Bonsai-2.5-27B-GGUF**（https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF）—— 三值 2-bit 量化在 27B 规模上的实现，下载近 47 万，说明极低比特方案已进入实用讨论。对关注推理成本、边缘部署与量化前沿的研究者，是比普通 GGUF 更值得深入的一个样本。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*