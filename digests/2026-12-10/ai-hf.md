# Hugging Face 热门模型日报 2026-12-10

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-10 14:29 UTC

---

# Hugging Face 热门模型日报（2026-12-10）

## 今日速览
今日榜首出现明显分化：Lightricks 的 **LTX-2.5** 以 15,041 周点赞大幅领跑，视频生成成为最大热点；Qwen4-35B-A3B 生态持续扩张，衍生量化、微调与去审查版本占据榜单近三分之一。unsloth 的 GGUF 版本下载量达 2,200 万，显示本地部署需求旺盛。google 在医疗与生物领域连发 medgemma-2 与 cellgemma，垂直模型继续细分。整体看，开源权重模型仍是主导，社区二次加工活跃度高于官方首发。

## 热门模型

### 🧠 语言模型（LLM、对话、指令微调）
- **[Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)** — Amazon-FMR｜👍 2,914｜⬇ 39,690
  亚马逊发布的对话式文本生成模型，凭高点赞进入前六，代表大厂开源对话模型的新动向。
- **[openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)** — openbmb｜👍 1,200｜⬇ 33,718
  MiniCPM5 系列 MoE 轻量模型（15B 总参/2.5B 激活），主打小体积高效率。
- **[Nanbeige/Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B)** — Nanbeige｜👍 554｜⬇ 2,847
  南北阁 3B 小型 LLM，小而可用的本地文本生成选择。
- **[black-forest-labs/flung-8b](https://huggingface.co/black-forest-labs/flung-8b)** — black-forest-labs｜👍 520｜⬇ 4,336
  BFL 涉足语言流建模的 8B 模型，标注为 feature-extraction，值得关注其非常规路线。

### 🎨 多模态与生成（图像、视频、音频、文本到X）
- **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — Lightricks｜👍 15,041｜⬇ 3,133,647
  视频生成模型，支持图生视频、文生视频、视频生视频，今日绝对热点。
- **[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)** — thinkingmachines｜👍 4,136｜⬇ 416,616
  基于 inkling2_loop 的对话式图文模型，点赞第二，属新兴家族首秀。
- **[baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG)** — baidu｜👍 3,030｜⬇ 35,075
  百度基于 deepseek_vl_v2 的 SVG 生成模型，主打"无限制"矢量图生成。
- **[google/medgemma-2-26B-A4B-it](https://huggingface.co/google/medgemma-2-26B-A4B-it)** — google｜👍 786｜⬇ 9,906
  Gemma4 医疗多模态 MoE 指令模型（26B/A4B）。
- **[google/medgemma-2-E4B-it](https://huggingface.co/google/medgemma-2-E4B-it)** — google｜👍 667｜⬇ 9,886
  同系列轻量 any-to-any 医疗模型，与 26B 版形成大小搭配。
- **[LumineResearch/Lumine2](https://huggingface.co/LumineResearch/Lumine2)** — LumineResearch｜👍 769｜⬇ 8,491
  基于 qwen3_5 的游戏/通用智能体，支持键鼠操作，agent 方向代表。
- **[Cactus-Compute/mirage](https://huggingface.co/Cactus-Compute/mirage)** — Cactus-Compute｜👍 779｜⬇ 133,492
  面向零样本目标检测与图像理解的视觉模型，下载量突出。
- **[ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev)** — ideogram-ai｜👍 508｜⬇ 1,481
  Ideogram 4.6 开发版图像编辑/生成模型。
- **[ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy)** — ideogram-ai｜👍 286｜⬇ 28,623
  面向 ComfyUI 的单文件版本，下载量远超原版，社区工作流适配活跃。
- **[GensPI/Vidu-S3](https://huggingface.co/GensPI/Vidu-S3)** — GensPI｜👍 495｜⬇ 0
  支持头像与视频编辑的图生视频模型，尚处零下载的早期阶段。
- **[CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)** — CohereLabs｜👍 729｜⬇ 15,019
  Cohere ASR v2 语音识别模型。
- **[CohereLabs/cohere-transcribe-2.0-nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano)** — CohereLabs｜👍 388｜⬇ 12,461
  同系列轻量 ASR 版本。

### 🔧 专用模型（医疗、生物、文档、领域）
- **[ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b)** — ibm-granite｜👍 1,057｜⬇ 24,835
  IBM 文档理解模型 v2，面向文档解析与图文提取。
- **[google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b)** — google｜👍 858｜⬇ 21,443
  Gemma4 文本架构的生物领域专用模型，单细胞方向。
- （医疗类 medgemma-2 两版见上）

### 📦 微调与量化（社区微调、GGUF、AWQ）
- **[unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)** — unsloth｜👍 3,116｜⬇ 22,053,345
  官方 Qwen4 的 GGUF 量化版本，下载量全榜第一（2,200 万+），本地部署主力。
- **[AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF)** — AtomicChat｜👍 2,259｜⬇ 6,120,465
  去审查 GGUF 版，点赞第三，去审查需求热度高。
- **[ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)** — ISTA-DASLab｜👍 1,360｜⬇ 2,238,683
  学术团队的 GSQ/RCO 混合精度量化方法，技术向量化代表。
- **[orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF)** — orcarouter｜👍 1,279｜⬇ 325,826
  abliterated 去对齐 GGUF 版，面向 llama.cpp 本地运行。
- **[Qwen/Qwen4-35B-A3B-FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8)** — Qwen｜👍 875｜⬇ 156,790
  官方 FP8 量化版本，配套服务端高效推理。
- **[strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata)** — strata-engine｜👍 795｜⬇ 1,325,352
  Strata 框架的 GGUF 改编，下载量可观。
- **[SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF)** — SC117｜👍 706｜⬇ 3,563,254
  abliterated + UD 量化的 GGUF，下载直逼 360 万。
- **[OpenUncensored/Qwen4-35B-A3B-Uncensored](https://huggingface.co/OpenUncensored/Qwen4-35B-A3B-Uncensored)** — OpenUncensored｜👍 688｜⬇ 10,747
  去审查非量化（safetensors）版本。
- **[OBLITERATUS/Qwen4-35B-A3B-OBLITERATED](https://huggingface.co/OBLITERATUS/Qwen4-35B-A3B-OBLITERATED)** — OBLITERATUS｜👍 679｜⬇ 262,352
  去对齐版本，同时提供 safetensors 与 GGUF。
- **[jesdga/Qwen4-35B-A3B-Basalt](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt)** — jesdga｜👍 550｜⬇ 3,040,247
  Basalt 社区微调，下载 300 万+，尽管任务标签缺失。
- **[sliderforthewin/Looped-Qwen4-35B-A3B](https://huggingface.co/sliderforthewin/Looped-Qwen4-35B-A3B)** — sliderforthewin｜👍 467｜⬇ 0
  循环深度/looped-transformer 实验性改造版，研究向，尚无下载。

## 生态信号
Qwen4-35B-A3B 是本周绝对主角：官方 MoE 基座加上 FP8，再到 unsloth、AtomicChat、ISTA-DASLab、orcarouter、SC117、OBLITERATUS 等十余个 GGUF/去审查/quant 衍生，形成完整的社区加工链，unsloth GGUF 下载破 2,200 万印证本地化狂潮。家族层面，Gemma4（医疗 medgemma-2、生物 cellgemma）与 Qwen 形成双子星；thinkingmachines、CohereLabs、Lightricks 等新面孔快速上榜。权重形态上，开源权重完全主导，未见闭源 API 类条目；量化活动高度集中在 GGUF，去审查/abliterated 衍生流量巨大，反映社区对可控性与本地部署的双重偏好。

## 值得探索
1. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — 今日点赞断层第一，且同时覆盖图生视频、文生视频、视频生视频多任务，是评估当前开源视频生成水位的最佳样本。
2. **[ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)** — 学术团队提出的 GSQ/RCO 混合精度量化，对研究"量化如何保精度"有直接参考价值，区别于纯工程型 GGUF。
3. **[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)** — 新家族 inkling2_loop 的对话式多模态模型，高点赞但信息较少，值得观察其架构与真实能力。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*