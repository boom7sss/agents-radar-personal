# Hugging Face 热门模型日报 2026-12-14

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-14 14:06 UTC

---

# Hugging Face 热门模型日报（2026-12-14）

## 一、今日速览

今日榜首由 **Qwen4-35B-A3B** 及其庞大的衍生生态统治：30 个热门模型中，围绕该基座的原生版、GGUF、量化与 abliterated 变体占据近三分之一席位。视频生成成为第二个热点，**Lightricks/LTX-2.5** 以 15,536 周点赞、324 万下载跃居全榜点赞第一、下载第三。多模态方向依旧强势，image-text-to-text 任务覆盖近半数模型。量化社区迭代速度加快，GSQ+RCO 混合精度、imatrix 等新方案已进入榜单。此外，**DeepSeek-V4.1-Flash-1214** 与 **GensPI/Vidu-S3** 均以 0 下载空降榜单，属典型的新发布预热现象。整体看，头部开源权重的社区再加工速度已明显快于官方迭代节奏。

## 二、热门模型

### 🧠 语言模型（LLM、对话模型、指令微调）

- **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**
  作者 Qwen ｜ 点赞 9,420 ｜ 下载 290,818
  官方 MoE 基座（任务标注为 image-text-to-text），Apache-2.0 开源，是今日全榜衍生生态的源头。

- **[Nanbeige/Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B)**
  作者 Nanbeige ｜ 点赞 1,479 ｜ 下载 10,420
  3B 规模 text-generation 小模型，以轻量路线进入榜单，适合关注小模型能力上限的读者。

- **[Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)**
  作者 Amazon-FMR ｜ 点赞 3,141 ｜ 下载 51,784
  亚马逊面向对话场景的模型，点赞排名全榜第六、下载 5 万余，是新晋大厂开源对话模型。

- **[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)**
  作者 thinkingmachines ｜ 点赞 4,390 ｜ 下载 468,384
  Inkling2_loop 架构的 MoE 对话模型，点赞排名第三，人气与下载量双高。

- **[thinkingmachines/Inkling-2-Mini-Base](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base)**
  作者 thinkingmachines ｜ 点赞 323 ｜ 下载 3,052
  同系列基座版本，供微调使用，热度明显低于对话微调版。

- **[BILGEM-AI/Bilge-9B-base](https://huggingface.co/BILGEM-AI/Bilge-9B-base)**
  作者 BILGEM-AI ｜ 点赞 436 ｜ 下载 4,594
  基于 qwen3 架构的 9B 基座，属地区性机构开源项目。

- **[deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)**
  作者 deepseek-ai ｜ 点赞 868 ｜ 下载 0
  当日发布、下载为 0 的 V4.1 Flash 版本，是榜单中最值得关注的新发布预热信号。

- **[CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)**
  作者 CohereLabs ｜ 点赞 991 ｜ 下载 26,424
  cohere_asr_v2 语音识别模型，属主流语音转写选项。

- **[CohereLabs/cohere-transcribe-2.0-nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano)**
  作者 CohereLabs ｜ 点赞 539 ｜ 下载 20,163
  同系列 nano 轻量版，下载量与完整版接近，体现小尺寸 ASR 的实际需求。

### 🎨 多模态与生成（图像、视频、音频、文本到X）

- **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**
  作者 Lightricks ｜ 点赞 15,536 ｜ 下载 3,249,537
  单文件扩散模型，覆盖 image/text-to-video 与 video-to-video，周点赞全榜第一、下载破 320 万，是今日最具号召力的发布。

- **[GensPI/Vidu-S3](https://huggingface.co/GensPI/Vidu-S3)**
  作者 GensPI ｜ 点赞 675 ｜ 下载 0
  面向 avatar 与视频编辑的 image-to-video 模型，零下载上榜，属新发布预热。

- **[ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev)**
  作者 ideogram-ai ｜ 点赞 1,050 ｜ 下载 6,432
  diffusers 规范的图像编辑/生成模型开发版，走标准管线发布。

- **[ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy)**
  作者 ideogram-ai ｜ 点赞 850 ｜ 下载 267,159
  同款模型的 ComfyUI 单文件封装，下载量为原版 40 倍以上，直观反映 ComfyUI 工作流在实际使用中的主导地位。

- **[baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG)**
  作者 baidu ｜ 点赞 3,253 ｜ 下载 40,463
  百度基于 deepseek_vl_v2 的多模态模型，标签含 feature-extraction，点赞排名靠前。

- **[google/magenta-realtime-3](https://huggingface.co/google/magenta-realtime-3)**
  作者 google ｜ 点赞 479 ｜ 下载 14,969
  实时音频生成模型（TFLite 格式，audio-to-audio/text-to-audio），附 arxiv:2508.04651。

- **[ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash)**
  作者 ACE-Music ｜ 点赞 665 ｜ 下载 3,428
  文本到音乐/歌曲生成模型，是榜单中少数音乐向条目。

- **[facebook/grog3d](https://huggingface.co/facebook/grog3d)**
  作者 facebook ｜ 点赞 296 ｜ 下载 572
  sparse-view 场景重建的 image-to-3d 模型，属 3D 方向的早期热度项目。

### 🔧 专用模型（代码、数学、医疗、嵌入）

- **[facebook/universal-brain-base](https://huggingface.co/facebook/universal-brain-base)**
  作者 facebook ｜ 点赞 387 ｜ 下载 35,262
  面向 EEG/fMRI 脑解码的专用基座模型，无标准任务标注，下载量在专用类中领先。

- **[SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B)**
  作者 SteelmanLabs ｜ 点赞 279 ｜ 下载 944
  0.8B 的 robotics/VLA 模型，覆盖 GUI、浏览器与 computer use 智能体场景。

- **[weightspacelabs/theta-3B](https://huggingface.co/weightspacelabs/theta-3B)**
  作者 weightspacelabs ｜ 点赞 443 ｜ 下载 4,009
  3B 的 foundation-model + model-embedding 定位，属新兴嵌入/基础模型方向。

- **[Cloudflare/clef-2](https://huggingface.co/Cloudflare/clef-2)**
  作者 Cloudflare ｜ 点赞 273 ｜ 下载 853
  基于 qwen4_moe 的多模态模型，是基础设施厂商进入模型层的代表条目。

### 📦 微调与量化（社区微调、GGUF、AWQ）

- **[unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)**
  作者 unsloth ｜ 点赞 3,798 ｜ 下载 28,462,711
  全榜下载量第一（2,846 万），本地部署的首选 GGUF 转换版。

- **[ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)**
  作者 ISTA-DASLab ｜ 点赞 2,123 ｜ 下载 4,099,129
  GSQ + RCO 混合精度量化，来自研究机构，是量化新方法进入主流的标志。

- **[AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF)**
  作者 AtomicChat ｜ 点赞 3,521 ｜ 下载 10,046,735
  去审查 GGUF 变体，下载破千万，是"uncensored"需求的规模化体现。

- **[SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF)**
  作者 SC117 ｜ 点赞 1,127 ｜ 下载 5,609,525
  abliterated + 非均匀量化 GGUF，560 万下载。

- **[orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF)**
  作者 orcarouter ｜ 点赞 1,621 ｜ 下载 428,154
  同为 abliterated GGUF，定位 llama.cpp 本地运行。

- **[strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata)**
  作者 strata-engine ｜ 点赞 993 ｜ 下载 1,772,063
  Strata 品牌 GGUF 量化版，下载 177 万。

- **[sergiogmn/Qwen4-35B-A3B-Cyber-GGUF](https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF)**
  作者 sergiogmn ｜ 点赞 487 ｜ 下载 863,786
  采用 imatrix + GSQ 的网络安全向微调量化版。

- **[ukisai/Swift-Qwen4-35B-A3B](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B)**
  作者 ukisai ｜ 点赞 456 ｜ 下载 2,184
  社区微调版而非量化版，下载量低，属早期尝试。

- **[jesdga/Qwen4-35B-A3B-Basalt](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt)**
  作者 jesdga ｜ 点赞 775 ｜ 下载 3,858,702
  基于 Qwen4-35B-A3B 的 finetune 变体（Basalt），下载近 386 万。

## 三、生态信号

本日榜单单一家族主导：**Qwen4-35B-A3B** 一个基座衍生出 13 个热门条目，涵盖官方版、GGUF、混合精度量化、uncensored、abliterated、Strata、Basalt 等，下载量合计覆盖榜单绝大部分流量。**Inkling-2** 与 **Qwen4** 并行，显示 MoE 已成默认架构选择。视频生成以 **Lightricks/LTX-2.5** 形成独立高峰，与 Qwen 生态互不重叠。开源权重依旧是流量绝对主体：上榜条目全部为可下载权重，闭源 API 无一条进入榜单。值得注意的两个活动方向：一是量化技术快速升级，ISTA-DASLab 的 GSQ+RCO 混合精度、imatrix、非均匀量化均已进入热门；二是消解对齐的微调（uncensored/abliterated）已规模化，合计下载超过 1,600 万，说明该需求已从边缘走向常规。此外 ComfyUI 封装版下载量为官方 diffusers 版 40 倍，反映出工作流封装对模型实际分发的决定作用。

## 四、值得探索

1. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — 周点赞 15,536、下载 324 万，是今日唯一独立于 Qwen 生态的爆款。单文件扩散模型同时覆盖文生视频、图生视频与视频编辑，适合作为视频生成能力的当前基线参考。

2. **[ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)** — 来自研究机构的 GSQ+RCO 混合精度量化方案，周点赞 2,123 且下载 410 万。若要研究量化后精度与体积的取舍，这是本日最具方法学价值的一条，可与 unsloth 标准 GGUF 做对照实验。

3. **[deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)** — 下载为 0 的当日新发布，标签含 text-generation 与 image-text-to-text，是榜单上信息最少但上行空间最大的条目，建议持续跟踪其后续下载与社区衍生情况。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*