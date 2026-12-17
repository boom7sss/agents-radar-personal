# Hugging Face 热门模型日报 2026-12-17

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-17 16:39 UTC

---

# Hugging Face 热门模型日报（2026-12-17）

## 今日速览

Lightricks/LTX-2.5 以 16,057 个周点赞数领跑全榜，成为本周最受关注的模型；Qwen4-35B-A3B 系列（原始模型及多个 GGUF 变体）占据榜单近三分之一席位，是当前最热的模型家族。生成式多模态继续走强：Ideogram-4.6-dev 与 ACE-Music-V1-Flash 分别切入图像编辑与音乐生成。社区量化活动繁忙，unsloth 与 AtomicChat 的 GGUF 版本下载量均达千万级。音频与语音方向也出现新亮点：CohereLabs 的转录模型和 fishaudio 的实时语音 agent 都登上榜单。

## 热门模型

### 🧠 语言模型（LLM、对话模型、指令微调）

- **Qwen/Qwen4-35B-A3B** — [链接](https://huggingface.co/Qwen/Qwen4-35B-A3B)
  - Qwen | 点赞 10,318 | 下载 378,565
  - Qwen4 MoE 系列的原生模型，也是本周所有衍生量化、微调版本的共同基座，热度来自母模型的强影响力。

- **Nanbeige/Nanbeige4.3-3B** — [链接](https://huggingface.co/Nanbeige/Nanbeige4.3-3B)
  - Nanbeige | 点赞 1,672 | 下载 18,506
  - 3B 参数量级的小型 LLM，在轻量本地部署场景中获得了较强关注。

- **BILGEM-AI/Bilge-9B-base** — [链接](https://huggingface.co/BILGEM-AI/Bilge-9B-base)
  - BILGEM-AI | 点赞 627 | 下载 7,510
  - 基于 qwen3 架构的 9B 基础模型，属于机构自研发布。

- **LoyalAI/loyal-6gb** — [链接](https://huggingface.co/LoyalAI/loyal-6gb)
  - LoyalAI | 点赞 355 | 下载 90,204
  - 采用三值（ternary）量化的对话模型，主打极小体积与工具调用能力。

### 🎨 多模态与生成（图像、视频、音频、文本到 X）

- **Lightricks/LTX-2.5** — [链接](https://huggingface.co/Lightricks/LTX-2.5)
  - Lightricks | 点赞 16,057 | 下载 3,390,345
  - 图生视频/文生视频扩散模型，本周点赞数第一，其较高的下载量也显示它已进入实际生产使用。

- **deepseek-ai/DeepSeek-V4.1-Flash-1214** — [链接](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)
  - deepseek-ai | 点赞 3,485 | 下载 66,827
  - DeepSeek V4.1 的 Flash 版本，属于图文输入模型，是本周官方体系中热度仅次于 Qwen4 的发布；其衍生量化版本也已大量出现。

- **ideogram-ai/Ideogram-4.6-dev** — [链接](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev)
  - ideogram-ai | 点赞 1,329 | 下载 9,175
  - 图像编辑与文生图扩散模型，配有 ComfyUI 单文件版本（见下方），形成配套发布。

- **ACE-Music/ACE-Music-V1-Flash** — [链接](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash)
  - ACE-Music | 点赞 1,042 | 下载 9,008
  - 文本到音频的音乐/歌曲生成模型，是榜单中少数音频生成方向的新发布。

- **thinkingmachines/Inkling-2-Mini** — [链接](https://huggingface.co/thinkingmachines/Inkling-2-Mini)
  - thinkingmachines | 点赞 4,571 | 下载 533,226
  - Inkling-2 loop MoE 架构的对话版多模态模型，是本周非 Qwen 体系中表现最突出的新模型。

- **thinkingmachines/Inkling-2-Mini-Base** — [链接](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base)
  - thinkingmachines | 点赞 512 | 下载 8,236
  - Inkling-2-Mini 的基础版，供社区继续微调。

- **baidu/Unlimited-SVG** — [链接](https://huggingface.co/baidu/Unlimited-SVG)
  - baidu | 点赞 3,465 | 下载 49,907
  - 基于 deepseek_vl_v2 的特征提取模型，指向 SVG 生成相关能力。

- **CohereLabs/cohere-transcribe-2.0** — [链接](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)
  - CohereLabs | 点赞 1,166 | 下载 40,276
  - 自动语音识别模型 cohere_asr_v2，属于音频理解方向的官方发布。

- **fishaudio/realtime1-mini-thinker** — [链接](https://huggingface.co/fishaudio/realtime1-mini-thinker)
  - fishaudio | 点赞 302 | 下载 1,418
  - 实时语音 agent 模型（audo-text-to-text），瞄准低延迟语音交互。

- **Cloudflare/clef-2** — [链接](https://huggingface.co/Cloudflare/clef-2)
  - Cloudflare | 点赞 489 | 下载 3,436
  - 基于 qwen4_moe 的图文模型，是 Cloudflare 首次出现在此类榜单中的发布。

### 🔧 专用模型（代码、数学、医疗、嵌入）

- **SteelmanLabs/Dexter-1-0.8B** — [链接](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B)
  - SteelmanLabs | 点赞 595 | 下载 3,645
  - 面向机器人、GUI 与浏览器操控的 0.8B 视觉语言动作模型（VLA），属于 agent 方向。

- **Sandflow/dust-research-v1-9b** — [链接](https://huggingface.co/Sandflow/dust-research-v1-9b)
  - Sandflow | 点赞 244 | 下载 1,089
  - 基于 qwen3_5 的 9B 模型，标签指向 image-to-3D 方向。

### 📦 微调与量化（社区微调、GGUF、AWQ）

- **unsloth/Qwen4-35B-A3B-GGUF** — [链接](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)
  - unsloth | 点赞 4,198 | 下载 34,959,868
  - 全榜下载量最高，是 Qwen4 的官方配套量化，已成为本地推理的事实标准入口。

- **AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF** — [链接](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF)
  - AtomicChat | 点赞 4,149 | 下载 13,846,172
  - 下载量居全榜第二，说明无审查微调版本有明显市场需求。

- **SC117/Qwen4-35B-A3B-abliterated-UD-GGUF** — [链接](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF)
  - SC117 | 点赞 1,452 | 下载 7,815,924
  - abliterated 无审查量化版本，下载量同样达到百万级。

- **ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF** — [链接](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)
  - ISTA-DASLab | 点赞 2,417 | 下载 5,480,647
  - 混合精度 GSQ-RCO 量化，属于学术机构的量化方法实践。

- **strata-engine/Qwen4-35B-A3B-Strata** — [链接](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata)
  - strata-engine | 点赞 1,211 | 下载 2,238,992
  - Strata 体系的 Qwen4 MoE 量化变体。

- **ideogram-ai/Ideogram-4.6-dev-Comfy** — [链接](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy)
  - ideogram-ai | 点赞 1,190 | 下载 431,816
  - 面向 ComfyUI 的 diffusion-single-file 打包版，下载量远超其原始 diffusers 版本，说明把模型封装成单文件再分发，引流效果明显。

- **unsloth/DeepSeek-V4.1-Flash-1214-GGUF** — [链接](https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF)
  - unsloth | 点赞 356 | 下载 1,021,422
  - DeepSeek-V4.1-Flash 的 GGUF 版本，显示其发布后迅速进入量化生态。

- **OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored** — [链接](https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored)
  - OpenUncensored | 点赞 528 | 下载 5,347
  - DeepSeek 新版的无审查微调，处于早期阶段。

- **AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF** — [链接](https://huggingface.co/AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF)
  - AtomicChat | 点赞 454 | 下载 269,389
  - 同时叠加“无审查 + GSQ-RCO 量化”的复合衍生版。

- **shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB** — [链接](https://huggingface.co/shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB)
  - shinmegamiboson | 点赞 469 | 下载 119,805
  - 使用 trellis 的极端体积压缩量化，名称直接标识了 10.6GB 的大小。

- **ukisai/Swift-Qwen4-35B-A3B** — [链接](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B)
  - ukisai | 点赞 645 | 下载 5,602
  - Swift 系微调，并配套有 GSQ-RCO 量化版本。

- **ukisai/Swift-Qwen4-35B-A3B-GSQ-RCO-GGUF** — [链接](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B-GSQ-RCO-GGUF)
  - ukisai | 点赞 319 | 下载 365,086
  - Swift 微调的 GSQ-RCO 量化版，是同一作者的微调与量化配套组合。

- **banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF** — [链接](https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF)
  - banyohavlusu23 | 点赞 400 | 下载 285,698
  - 面向编码的蒸馏微调 GGUF。

- **ego-ai/Gemma-4-31B-Persona-Voice-GGUF** — [链接](https://huggingface.co/ego-ai/Gemma-4-31B-Persona-Voice-GGUF)
  - ego-ai | 点赞 317 | 下载 185,718
  - Gemma-4 的人格化语音/语音到语音 GGUF 变体。

## 生态信号

Qwen4-35B-A3B 已确立为本周期的主导基座：30 个模型中有 10 个直接衍生自它，覆盖量化、无审查、编码蒸馏与 Swift 微调等方向。DeepSeek-V4.1-Flash 发布一周内就形成完整的 GGUF 与微调链条，Inkling-2 则是最值得跟踪的第三方新家族。开源权重依旧主导热度：榜单上没有闭源 API 类项目，官方发布与社区衍生并行繁荣。量化是社区热度最高的环节，unsloth 与 AtomicChat 的下载量以千万计，GSQ-RCO、trellis 等新方法也开始被大规模分发；“无审查/abliterated”微调占据多个高下载席位，反映本地部署用户的明显偏好。

## 值得探索

- **unsloth/Qwen4-35B-A3B-GGUF**（[链接](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)）：3,495 万下载量使其成为事实上的本地部署入口，适合作为评估 Qwen4 MoE 能力的标准起点，并可对比不同量化精度与吞吐表现。

- **ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF**（[链接](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)）：由学术机构提供的混合精度 GSQ-RCO 量化，在同样是 Qwen4 基座的一众量化中提供了方法学上的独立参照，适合做量化质量对比研究。

- **thinkingmachines/Inkling-2-Mini**（[链接](https://huggingface.co/thinkingmachines/Inkling-2-Mini)）：在 Qwen4 与 DeepSeek 主导的榜单中，它凭借非主流家族取得 4,571 赞和 53 万下载，inkling2_loop MoE 架构值得关注其是否形成新的基座谱系。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*