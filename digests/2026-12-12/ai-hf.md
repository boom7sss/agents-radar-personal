# Hugging Face 热门模型日报 2026-12-12

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-12 14:48 UTC

---

# Hugging Face 热门模型日报（2026-12-12）

## 今日速览

今日榜单几乎被 **Qwen4-35B-A3B** 生态主导：30 个热门模型中，原生版本及其 GGUF、反审查、FP8 变体合计超过 12 个，形成明显的"一模型多社区"扩散格局。**Lightricks/LTX-2.5** 以 15,307 周点赞断层第一，是本周最热门的非 Qwen 模型，显示视频生成持续升温。量化社区活跃度惊人——unsloth 的 GGUF 版本下载量达 2,627 万，远超原模型。闭源协作型发布（Amazon、Cohere、Google、Thinking Machines）与开源社区微调同台竞争，开源权重仍是 Hub 主流。

---

## 热门模型

### 🧠 语言模型（LLM、对话模型、指令微调）

- **Qwen/Qwen4-35B-A3B**（[链接](https://huggingface.co/Qwen/Qwen4-35B-A3B)）
  Qwen ｜ 点赞 8,772 ｜ 下载 269,386
  本周绝对核心模型，A3B 稀疏 MoE 架构的旗舰多模态对话模型，整个榜单的衍生生态都围绕它展开。

- **Amazon-FMR/Ergo**（[链接](https://huggingface.co/Amazon-FMR/Ergo)）
  Amazon-FMR ｜ 点赞 3,074 ｜ 下载 48,112
  Amazon 推出的对话式文本生成模型，凭借大厂背书和新架构标签进入趋势榜前列。

- **Nanbeige/Nanbeige4.3-3B**（[链接](https://huggingface.co/Nanbeige/Nanbeige4.3-3B)）
  Nanbeige ｜ 点赞 1,178 ｜ 下载 8,899
  轻量级 3B 文本生成模型，小参数路线在巨模型热潮中保持独立关注度。

- **openbmb/MiniCPM5-15B-A2.5B**（[链接](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)）
  openbmb ｜ 点赞 1,280 ｜ 下载 42,273
  MiniCPM5 系列 MoE 模型，以 15B 总参 / 2.5B 激活的高效配比主打端侧与低成本部署。

---

### 🎨 多模态与生成（图像、视频、音频、文本到X）

- **Lightricks/LTX-2.5**（[链接](https://huggingface.co/Lightricks/LTX-2.5)）
  Lightricks ｜ 点赞 15,307 ｜ 下载 3,191,351
  本周点赞榜首，支持图生视频、文生视频与视频改写的全能视频扩散模型，是当前视频生成赛道最热发布。

- **thinkingmachines/Inkling-2-Mini**（[链接](https://huggingface.co/thinkingmachines/Inkling-2-Mini)）
  thinkingmachines ｜ 点赞 4,295 ｜ 下载 451,582
  Thinking Machines 的轻量多模态对话模型，inkling2_loop 架构引发社区关注。

- **baidu/Unlimited-SVG**（[链接](https://huggingface.co/baidu/Unlimited-SVG)）
  baidu ｜ 点赞 3,185 ｜ 下载 38,963
  百度基于 deepseek_vl_v2 的 SVG 生成/特征提取模型，瞄准矢量化视觉内容生成这一垂直场景。

- **ideogram-ai/Ideogram-4.6-dev**（[链接](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev)）
  ideogram-ai ｜ 点赞 876 ｜ 下载 5,285
  图像编辑方向的开发版扩散模型，配套 ComfyUI 单文件版本（[Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy)，点赞 675 / 下载 226,219）形成"原生 + ComfyUI"双发布。

- **GensPI/Vidu-S3**（[链接](https://huggingface.co/GensPI/Vidu-S3)）
  GensPI ｜ 点赞 603 ｜ 下载 0
  数字人/虚拟形象视频编辑模型，虽下载为 0 但凭新品类标签上榜。

- **CohereLabs/cohere-transcribe-2.0**（[链接](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)）
  CohereLabs ｜ 点赞 896 ｜ 下载 23,495
  Cohere 新一代语音识别模型，另有 nano 版（[链接](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano)，点赞 475 / 下载 18,006）覆盖轻量场景。

- **google/magenta-realtime-3**（[链接](https://huggingface.co/google/magenta-realtime-3)）
  google ｜ 点赞 391 ｜ 下载 12,992
  Google 实时音乐/音频生成模型，TFLite 格式意味着面向端侧实时推理。

- **ACE-Music/ACE-Music-V1-Flash**（[链接](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash)）
  ACE-Music ｜ 点赞 340 ｜ 下载 1,251
  歌曲生成模型，音乐生成细分赛道的新入局者。

- **Cactus-Compute/mirage**（[链接](https://huggingface.co/Cactus-Compute/mirage)）
  Cactus-Compute ｜ 点赞 868 ｜ 下载 142,651
  图生文 + 零样本目标检测的多模态模型，切入视觉理解细分任务。

- **LumineResearch/Lumine2**（[链接](https://huggingface.co/LumineResearch/Lumine2)）
  LumineResearch ｜ 点赞 879 ｜ 下载 11,206
  基于 qwen3_5 的游戏/通用智能体模型，支持键鼠操作，agent 方向的多模态尝试。

---

### 🔧 专用模型（代码、数学、医疗、嵌入）

- **google/medgemma-2-E4B-it**（[链接](https://huggingface.co/google/medgemma-2-E4B-it)）
  google ｜ 点赞 772 ｜ 下载 12,582
  Gemma4 架构的医疗多模态 any-to-any 模型，医疗垂直领域的官方微调版本。

- **facebook/universal-brain-base**（[链接](https://huggingface.co/facebook/universal-brain-base)）
  facebook ｜ 点赞 320 ｜ 下载 27,627
  Meta 的脑解码基础模型，支持 EEG/fMRI，神经科学 × AI 交叉方向。

- **weightspacelabs/theta-3B**（[链接](https://huggingface.co/weightspacelabs/theta-3B)）
  weightspacelabs ｜ 点赞 370 ｜ 下载 2,468
  定位为 foundation-model / model-embedding 的 3B 专用模型，方向尚属新颖。

---

### 📦 微调与量化（社区微调、GGUF、AWQ）

- **unsloth/Qwen4-35B-A3B-GGUF**（[链接](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)）
  unsloth ｜ 点赞 3,531 ｜ 下载 **26,277,564**
  全场下载量第一，unsloth 出品的 GGUF 量化版，是本地部署者的首选入口。

- **ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF**（[链接](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)）
  ISTA-DASLab ｜ 点赞 1,867 ｜ 下载 3,618,347
  采用 GSQ/RCO 混合精度量化的学术版 GGUF，量化方法本身即研究热点。

- **AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF**（[链接](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF)）
  AtomicChat ｜ 点赞 3,193 ｜ 下载 8,804,525
  去审查 GGUF 版本，下载量巨大，反映社区对无限制模型的高需求。

- **SC117/Qwen4-35B-A3B-abliterated-UD-GGUF**（[链接](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF)）
  SC117 ｜ 点赞 950 ｜ 下载 4,930,537
  abliterated 去对齐 + UD 量化组合，是反审查量化的又一主力变体。

- **orcarouter/Qwen4-35B-A3B-abliterated-GGUF**（[链接](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF)）
  orcarouter ｜ 点赞 1,542 ｜ 下载 410,785
  面向本地推理的去审查 GGUF，与 SC117 版本构成同类竞争。

- **sergiogmn/Qwen4-35B-A3B-Cyber-GGUF**（[链接](https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF)）
  sergiogmn ｜ 点赞 428 ｜ 下载 681,873
  采用 imatrix/GSQ 量化的"Cyber"风格微调版，主打网络安全场景。

- **strata-engine/Qwen4-35B-A3B-Strata**（[链接](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata)）
  strata-engine ｜ 点赞 924 ｜ 下载 1,617,272
  Strata 引擎的 MoE 微调量化版，下载量可观。

- **jesdga/Qwen4-35B-A3B-Basalt**（[链接](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt)）
  jesdga ｜ 点赞 689 ｜ 下载 3,620,596
  Basalt 微调版，基于 Qwen4-35B-A3B 的 finetune，下载量突破 360 万。

- **sliderforthewin/Looped-Qwen4-35B-A3B**（[链接](https://huggingface.co/sliderforthewin/Looped-Qwen4-35B-A3B)）
  sliderforthewin ｜ 点赞 546 ｜ 下载 0
  实验性 looped-transformer / 循环深度改造版本，架构探索意味浓厚。

- **ukisai/Swift-Qwen4-35B-A3B**（[链接](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B)）
  ukisai ｜ 点赞 240 ｜ 下载 829
  轻量社区微调版，热度相对较低但属同一生态。

- **Qwen/Qwen4-35B-A3B-FP8**（[链接](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8)）
  Qwen ｜ 点赞 989 ｜ 下载 186,128
  官方 FP8 量化版，面向高效推理，是官方给出的部署基准。

---

## 生态信号

**Qwen4-35B-A3B 一家独大。** 30 个热门模型中 12 个是其衍生，涵盖官方 FP8、unsloth GGUF、学术量化（GSQ/RCO）、去审查（abliterated/uncensored）与社区微调（Basalt/Strata/Cyber），单模型撑起榜单近半壁江山，说明 MoE 架构已具备强大的社区二次创作粘性。**开源权重明显压过闭源**：Google、Amazon、Cohere、Meta 均以开放权重形式上榜，而非 API 独占。**量化是流量入口**：unsloth GGUF 以 2,627 万下载遥遥领先原模型，ISTA-DASLab 的混合精度量化和 abliterated 去对齐版本各占高地，显示"可本地跑、可脱缰"仍是社区核心驱动力。视频生成（LTX-2.5）与音频实时生成（magenta-realtime-3）是除 LLM 外最热的两条副线。

---

## 值得探索

1. **Lightricks/LTX-2.5**（[链接](https://huggingface.co/Lightricks/LTX-2.5)）
   本周点赞断层第一（15,307），单一模型覆盖图生视频、文生视频、视频改写三类任务，且下载量达 319 万，是当前开源视频生成的能力标杆，值得作为视频管线首选评估。

2. **ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF**（[链接](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)）
   混合精度量化（GSQ + RCO）的学术实现，适合研究者对比不同量化策略在 MoE 模型上的精度-体积权衡，是量化方法学的一手样本。

3. **thinkingmachines/Inkling-2-Mini**（[链接](https://huggingface.co/thinkingmachines/Inkling-2-Mini)）
   在 Qwen 生态之外获得 4,295 点赞的少数多模态模型，inkling2_loop 架构属非主流设计，适合关注新架构路线的读者深入测试。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*