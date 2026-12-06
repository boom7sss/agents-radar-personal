# Hugging Face 热门模型日报 2026-12-06

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-06 18:44 UTC

---

# Hugging Face 热门模型日报（2026-12-06）

## 一、今日速览

今日榜首由 **Qwen/Qwen3.8-27B** 以 21,067 点赞领跑全榜，Qwen 家族同时在榜内占据多个席位；视频生成模型 **Lightricks/LTX-2.5** 以 14,448 点赞、315 万下载成为下载量最高的生成类模型。多模态（image-text-to-text）任务几乎主导整份榜单，Qwen4-35B-A3B 衍生出 GGUF、FP8、abliterated 等大量社区变体，量化与去审查（uncensored）微调活动非常活跃。Amazon 的 **Ergo** 与 thinkingmachines 的 **Inkling-2-Mini** 作为新基座分别获得高热度和可观下载。小体量专用模型（文档、医疗、生物、OCR）也稳定上榜，显示垂类落地需求持续。

---

## 二、热门模型

### 🧠 语言模型（LLM、对话模型、指令微调）

- **[Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B)** — Qwen｜点赞 21,067｜下载 4,305,162
  Qwen 最新旗舰基座，本周榜单最高热度，兼具多模态输入与对话能力，是榜单第一大流量来源。

- **[Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)** — Amazon-FMR｜点赞 2,466｜下载 22,534
  Amazon 推出的对话式文本生成新基座，高热低下载，处于发布早期关注阶段。

- **[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)** — thinkingmachines｜点赞 4,009｜下载 350,195
  采用 inkling2_loop 架构的多模态对话模型，采用新型循环架构，热度与下载双高。

- **[openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)** — openbmb｜点赞 859｜下载 11,332
  MiniCPM 第五代 MoE 模型，以稀疏激活实现轻量文本生成。

- **[prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF)** — prism-ml｜点赞 1,320｜下载 1,163,594
  三值（ternary / 2-bit）量化文本模型，压缩率极高且下载破百万。

- **[black-forest-labs/flung-8b](https://huggingface.co/black-forest-labs/flung-8b)** — black-forest-labs｜点赞 249｜下载 1,456
  基于 language-flow 架构的新文本模型，作者背景使其受到关注。

### 🎨 多模态与生成（图像、视频、音频、文本到X）

- **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — Lightricks｜点赞 14,448｜下载 3,151,674
  支持图生视频、文生视频、视频生视频的旗舰视频模型，榜单下载量冠军。

- **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)** — Qwen｜点赞 5,710｜下载 102,783
  Qwen4 系列 MoE 多模态新作，是本周衍生生态（GGUF/FP8/去审查）的核心基座。

- **[baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG)** — baidu｜点赞 2,450｜下载 25,432
  百度基于 deepseek_vl_v2 的多模态模型，主打 SVG 生成，属少见细分方向。

- **[kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)** — kandinskylab｜点赞 1,053｜下载 10,023
  Kandinsky 图像超分辨率模型，面向图像到图像增强。

- **[Qwen/Qwen4-35B-A3B-FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8)** — Qwen｜点赞 542｜下载 62,978
  Qwen4-35B-A3B 的官方 FP8 量化版，便于高效部署。

- **[LumineResearch/Lumine2](https://huggingface.co/LumineResearch/Lumine2)** — LumineResearch｜点赞 453｜下载 3,086
  基于 qwen3_5 的通用游戏智能体（键鼠操作），面向 agent 场景。

- **[facebook/sam-3d-body-dinov3](https://huggingface.co/facebook/sam-3d-body-dinov3)** — facebook｜点赞 2,503｜下载 26,819
  Meta 的 3D 人体网格恢复与姿态估计模型，热度高但下载偏低。

### 🔧 专用模型（代码、数学、医疗、嵌入）

- **[google/medgemma-2-26B-A4B-it](https://huggingface.co/google/medgemma-2-26B-A4B-it)** — google｜点赞 433｜下载 5,446
  面向医疗的 Gemma4 多模态指令模型，MoE 稀疏架构。

- **[google/medgemma-2-E4B-it](https://huggingface.co/google/medgemma-2-E4B-it)** — google｜点赞 292｜下载 4,575
  医疗多模态 any-to-any 小模型版本。

- **[google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b)** — google｜点赞 617｜下载 14,517
  面向生物学的 Gemma4 文本模型，垂类科学方向。

- **[ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b)** — ibm-granite｜点赞 645｜下载 12,872
  IBM 文档理解模型第二代，2B 小体量专注文档场景。

- **[PaddlePaddle/PaddleOCR-VL-1.8](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8)** — PaddlePaddle｜点赞 488｜下载 19,160
  基于 ERNIE4.5 的 OCR 视觉语言模型更新版。

- **[mistralai/Mistral-Multimodal-Embed-1B](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B)** — mistralai｜点赞 711｜下载 7,498
  Mistral 多模态嵌入模型，主打视频-文本检索。

### 📦 微调与量化（社区微调、GGUF、AWQ）

- **[unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)** — unsloth｜点赞 2,045｜下载 11,246,009
  Qwen4-35B-A3B 的 GGUF 量化版，下载量超千万，是本地部署主力。

- **[AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF)** — AtomicChat｜点赞 1,017｜下载 1,876,298
  基于 abliteration 的去审查 GGUF 版，下载量接近两百万。

- **[orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF)** — orcarouter｜点赞 677｜下载 228,587
  面向本地的 abliterated GGUF 量化版。

- **[SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF)** — SC117｜点赞 225｜下载 777,324
  去审查 + UD 量化的 GGUF 变体。

- **[OpenUncensored/Qwen4-35B-A3B-Uncensored](https://huggingface.co/OpenUncensored/Qwen4-35B-A3B-Uncensored)** — OpenUncensored｜点赞 356｜下载 4,712
  Qwen4-35B-A3B 的非量化去审查 safetensors 版。

- **[strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata)** — strata-engine｜点赞 274｜下载 593,545
  Strata 引擎的 MoE GGUF 优化版本。

- **[ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)** — ISTA-DASLab｜点赞 324｜下载 0
  学术机构提出的 GSQ/RCO 混合精度量化研究版，暂无下载。

- **[sliderforthewin/Looped-Qwen4-35B-A3B](https://huggingface.co/sliderforthewin/Looped-Qwen4-35B-A3B)** — sliderforthewin｜点赞 229｜下载 0
  基于循环 Transformer / 递归深度的实验性改造。

- **[alesha-pro/Looped-Qwen3.8-Flash-Next](https://huggingface.co/alesha-pro/Looped-Qwen3.8-Flash-Next)** — alesha-pro｜点赞 358｜下载 0
  同上思路的循环架构实验，支持 vLLM/CUDA。

- **[OpenUncensored/Ergo-Uncensored](https://huggingface.co/OpenUncensored/Ergo-Uncensored)** — OpenUncensored｜点赞 367｜下载 3,420
  Amazon Ergo 的去审查微调版。

- **[poseljacob/Inkling-2-Mini-tweet-v5](https://huggingface.co/poseljacob/Inkling-2-Mini-tweet-v5)** — poseljacob｜点赞 522｜下载 0
  Inkling-2-Mini 的 LoRA 微调，面向推文 AI 检测。

---

## 三、生态信号

Qwen 家族是本周绝对主导者：Qwen3.8-27B 领跑点赞，Qwen4-35B-A3B 派生出的 GGUF、FP8、abliterated、Strata、循环改造等变体遍布多个分类，形成“一个基座、多种衍生”的网络。开源权重仍然占据榜单绝大多数，闭源厂商（Amazon、Lightricks、BFL、Mistral）多以开放权重形式参与。量化活动极为活跃，unsloth 的 GGUF 下载破千万、三值/2-bit 量化破百万，说明本地高效部署需求强劲；去审查（uncensored/abliterated）微调已形成稳定群体。此外循环/递归深度等架构实验（Looped 系列）虽零下载但热度不低，值得持续观察。

---

## 四、值得探索

1. **[Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B)** — 本周热度与下载双第一的旗舰基座，适合作为评测 Qwen 最新能力与下游微调的首选起点。

2. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — 支持多向视频转换且下载超三百万，视频生成实际落地价值最高，值得优先试用。

3. **[prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF)** — 三值/2-bit 量化路线在 27B 规模上的实践，对研究极限压缩与本地部署的读者有较高参考价值。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*