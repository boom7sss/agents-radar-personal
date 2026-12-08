# Hugging Face 热门模型日报 2026-12-08

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-08 10:56 UTC

---

# Hugging Face 热门模型日报（2026-12-08）

## 今日速览

今日榜单最大的亮点是 Lightricks 的 LTX-2.5 视频生成模型，以 14,661 点赞高居榜首，下载量也突破 316 万。Qwen4-35B-A3B 生态全面爆发，官方版本、GGUF 量化、FP8、社区微调与“去审查”（abliterated/uncensored）变种合计占据榜单近半席位。视频、语音等生成类模型密集登场（LTX-2.5、Vidu-S3、Cohere Transcribe 2.0），显示多模态赛道持续升温。量化领域出现新动向：三元/2-bit 量化（Ternary-Bonsai）与混合精度 GSQ-RCO 方案受关注。

## 热门模型

### 🧠 语言模型

**[Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)**
Amazon-FMR | 2,661 点赞 · 27,306 下载
来自 Amazon 的全新对话式文本生成模型，自带 ergo 架构标签，属于新家族首次上榜。

**[openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)**
openbmb | 978 点赞 · 16,940 下载
MiniCPM 第五代 MoE 模型，15B 总参数仅激活 2.5B，主打高效推理。

**[prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF)**
prism-ml | 1,380 点赞 · 1,205,913 下载
27B 三元（2-bit）量化 GGUF 模型，下载量已破百万，超低比特量化正走向实用化。

**[strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata)**
strata-engine | 554 点赞 · 831,680 下载
基于 Qwen4 MoE 的 Strata 社区优化版本，GGUF 格式下载量可观。

### 🎨 多模态与生成

**[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**
Lightricks | 14,661 点赞 · 3,164,041 下载
今日点赞与下载双料冠军，单一文件扩散权重支持图生视频、文生视频、视频生视频，是本周最受瞩目的视频生成发布。

**[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)**
thinkingmachines | 4,065 点赞 · 368,402 下载
Thinking Machines 的 Inkling 2 循环架构多模态对话模型，以 4 千点赞位居第二。

**[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**
Qwen | 6,657 点赞 · 133,411 下载
本周点赞最多的语言类旗舰，35B MoE 多模态模型，Apache-2.0 授权，是整个 Qwen4 生态的源头。

**[baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG)**
baidu | 2,737 点赞 · 28,491 下载
基于 deepseek_vl_v2 架构的百度多模态模型，聚焦 SVG 生成方向。

**[kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)**
kandinskylab | 1,207 点赞 · 10,616 下载
Kandinsky 系列图像超分辨率扩散模型，diffusers 生态可直接接入。

**[LumineResearch/Lumine2](https://huggingface.co/LumineResearch/Lumine2)**
LumineResearch | 591 点赞 · 4,014 下载
基于 qwen3_5 的通用游戏智能体，通过键鼠操作环境，属 agent 方向新尝试。

**[Cactus-Compute/mirage](https://huggingface.co/Cactus-Compute/mirage)**
Cactus-Compute | 555 点赞 · 117,007 下载
面向零样本目标检测与图像理解的端侧多模态模型。

**[GensPI/Vidu-S3](https://huggingface.co/GensPI/Vidu-S3)**
GensPI | 200 点赞 · 0 下载
数字人/视频编辑方向的图生视频模型，刚发布尚无下载量。

**[CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)** / **[cohere-transcribe-2.0-nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano)**
CohereLabs | 336 / 149 点赞 · 均 10 下载
Cohere 新一代语音识别模型及轻量 nano 版，刚上线、下载数据尚在萌芽。

### 🔧 专用模型

**[google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b)**
google | 697 点赞 · 16,530 下载
Gemma4 家族面向生物学的专业文本模型，是 Gemma 垂直领域扩展的信号。

**[google/medgemma-2-E4B-it](https://huggingface.co/google/medgemma-2-E4B-it)** / **[medgemma-2-26B-A4B-it](https://huggingface.co/google/medgemma-2-26B-A4B-it)**
google | 419 / 556 点赞
MedGemma 2 代医疗多模态模型，同时提供 E4B 与 26B-A4B 两个规格。

**[ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b)**
ibm-granite | 761 点赞 · 15,436 下载
IBM 面向文档理解的多模态小模型，属 granite_docling 系列迭代。

**[black-forest-labs/flung-8b](https://huggingface.co/black-forest-labs/flung-8b)**
black-forest-labs | 327 点赞 · 2,217 下载
BFL 的 flung 语言流/特征抽取模型，偏离其擅长的图像生成，值得关注其新方向。

### 📦 微调与量化

**[unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)**
unsloth | 2,541 点赞 · **14,430,809 下载**
全榜下载量冠军，Qwen4 官方 GGUF 量化版，是本地部署的主力渠道。

**[AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF)**
AtomicChat | 1,499 点赞 · 3,389,710 下载
去审查版 GGUF，下载量排名第二，反映社区对无限制版本的需求。

**[SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF)**
SC117 | 370 点赞 · 1,578,002 下载
abliterated 去对齐量化版本，下载量破 157 万。

**[orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF)**
orcarouter | 876 点赞 · 260,664 下载
另一条 abliterated GGUF 路线，面向本地 llama.cpp 场景。

**[ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)**
ISTA-DASLab | 892 点赞 · 491,350 下载
学术团队推出的 GSQ-RCO 混合精度量化方案，量化研究新成果。

**[Qwen/Qwen4-35B-A3B-FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8)**
Qwen | 648 点赞 · 91,155 下载
官方 FP8 版本，为服务端部署提供精度与效率的平衡。

**[OpenUncensored/Qwen4-35B-A3B-Uncensored](https://huggingface.co/OpenUncensored/Qwen4-35B-A3B-Uncensored)** · 449 点赞 · 6,679 下载；**[OBLITERATUS/Qwen4-35B-A3B-OBLITERATED](https://huggingface.co/OBLITERATUS/Qwen4-35B-A3B-OBLITERATED)** · 452 点赞 · 119,254 下载；**[strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata)**（见上）；**[SC117/Qwen4-35B-A3B-abliterated-Strata](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-Strata)** · 285 点赞 · 255,666 下载 — 均为 Qwen4 社区去审查/Strata 派生变种，形成百花齐放的局面。

**[sliderforthewin/Looped-Qwen4-35B-A3B](https://huggingface.co/sliderforthewin/Looped-Qwen4-35B-A3B)** · 303 点赞 · 0 下载 与 **[alesha-pro/Looped-Qwen3.8-Flash-Next](https://huggingface.co/alesha-pro/Looped-Qwen3.8-Flash-Next)** · 400 点赞 · 0 下载 — 循环深度（recurrent-depth）架构实验模型，均刚发布、尚无下载，代表社区对循环 Transformer 的探索兴趣。

（注：原表 30 个中 Qwen4 相关衍生版本数量众多，此处按类别归并呈现，未逐一展开同类变种。）

## 生态信号

Qwen4-35B-A3B 无疑是最强势的家族：官方基座 + FP8 + 多家 GGUF 量化 + 大量 abliterated/uncensored/Strata 微调，覆盖从云端服务到本地部署的完整链条，形成“一个基座、生态扩散”的典型格局。Trending 下载量显示，社区对开放权重 + 本地量化的需求极其旺盛（unsloth GGUF 破 1400 万下载）。量化创新明显活跃——三元 2-bit、GSQ-RCO 混合精度、循环深度实验模型同台，说明在算力约束下“更低比特、更高效率”成为开源主攻方向。生成类方面视频（LTX-2.5）与语音（Cohere）的双线推进，显示多模态开源正在从文本/图像向视频和音频扩张。另需注意去审查版本的高下载量，反映开源社区对“对齐限制”的持续规避行为。

## 值得探索

1. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — 今日绝对焦点，单文件即可覆盖图生视频/文生视频/视频生视频三类任务，316 万下载说明已具实操价值，是研究视频生成落地的最佳样本。
2. **[prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF)** — 27B 三元 2-bit 量化且下载破百万，是评估“极低比特量化是否可用”的关键案例，对端侧部署研究意义大。
3. **[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)** — 采用 inkling2_loop 循环架构的多模态模型，代表了非主流架构路线，值得研究者对比其与常规 Transformer 的效率差异。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*