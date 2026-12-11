# Hugging Face 热门模型日报 2026-12-11

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-11 15:08 UTC

---

# Hugging Face 热门模型日报（2026-12-11）

## 今日速览

今日榜单由 Qwen4-35B-A3B 生态全面主导：从官方原版、FP8 到 Unsloth/SC117 等社区 GGUF，30 席中 13 席是该模型的衍生版本。视频生成成为最大单点亮点，Lightricks 的 LTX-2.5 以 15,175 点赞高居全榜第一。Thinking Machines 的 Inkling-2-Mini（4,218 赞）和百度 Unlimited-SVG（3,125 赞）显示多模态新品仍有强吸引力。Amazon 的 Ergo（3,008 赞）是唯一进入前列的非 Qwen 语言模型。量化侧，"无审查/abliterated"变体下载量惊人，Unsloth 版单周下载已超 2,400 万。

## 热门模型

### 🧠 语言模型（LLM、对话模型、指令微调）

- **Amazon-FMR/Ergo** — https://huggingface.co/Amazon-FMR/Ergo
  Amazon-FMR | 点赞 3,008 | 下载 43,114
  亚马逊推出的对话型文本生成模型，凭借大厂背书与前列点赞进入榜单。

- **openbmb/MiniCPM5-15B-A2.5B** — https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B
  openbmb | 点赞 1,237 | 下载 35,308
  MiniCPM 第五代 MoE 小模型（15B 总参/2.5B 激活），以高性价比稀疏架构受到关注。

- **Nanbeige/Nanbeige4.3-3B** — https://huggingface.co/Nanbeige/Nanbeige4.3-3B
  Nanbeige | 点赞 688 | 下载 5,992
  南北阁 3B 级文本生成模型，代表轻量开源 LLM 的持续迭代。

- **black-forest-labs/flung-8b** — https://huggingface.co/black-forest-labs/flung-8b
  black-forest-labs | 点赞 558 | 下载 4,878
  BFL 以 "flung / language-flow" 标签发布的新架构模型，标注为 feature-extraction 任务，引发社区好奇。

- **sliderforthewin/Looped-Qwen4-35B-A3B** — https://huggingface.co/sliderforthewin/Looped-Qwen4-35B-A3B
  sliderforthewin | 点赞 503 | 下载 0
  基于 Qwen4-35B-A3B 的循环 Transformer / 递归深度实验性改造，属研究型发布（尚无下载）。

### 🎨 多模态与生成（图像、视频、音频、文本到X）

- **Lightricks/LTX-2.5** — https://huggingface.co/Lightricks/LTX-2.5
  Lightricks | 点赞 15,175 | 下载 3,148,309
  支持图生视频、文生视频与视频编辑的扩散单文件模型，今日全榜点赞第一，视频生成需求集中爆发。

- **thinkingmachines/Inkling-2-Mini** — https://huggingface.co/thinkingmachines/Inkling-2-Mini
  thinkingmachines | 点赞 4,218 | 下载 432,732
  Thinking Machines 的对话型图文模型（inkling2_loop 架构），是本周最受关注的新晋多模态发布之一。

- **baidu/Unlimited-SVG** — https://huggingface.co/baidu/Unlimited-SVG
  baidu | 点赞 3,125 | 下载 36,815
  基于 deepseek_vl_v2 的百度图文特征提取模型，面向 SVG 相关任务，是少见的"矢量图 × 多模态"方向。

- **ideogram-ai/Ideogram-4.6-dev** — https://huggingface.co/ideogram-ai/Ideogram-4.6-dev
  ideogram-ai | 点赞 751 | 下载 3,749
  Ideogram 4.6 开发版扩散模型，支持图像编辑与文生图，扩展了设计类生成能力。

- **ideogram-ai/Ideogram-4.6-dev-Comfy** — https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy
  ideogram-ai | 点赞 517 | 下载 116,145
  同一模型的 ComfyUI 单文件版本，下载量远高于原版，体现 ComfyUI 工作流的分发优势。

- **GensPI/Vidu-S3** — https://huggingface.co/GensPI/Vidu-S3
  GensPI | 点赞 559 | 下载 0
  面向虚拟人/视频编辑的图生视频模型，标签覆盖 video-to-video，尚处预览阶段（零下载）。

- **google/magenta-realtime-3** — https://huggingface.co/google/magenta-realtime-3
  google | 点赞 332 | 下载 10,158
  Google Magenta 实时音频模型第三版（TFLite），支持文生音频与音频转换，附 arXiv 引用。

### 🔧 专用模型（代码、数学、医疗、嵌入）

- **SC117 无（医疗）google/medgemma-2-26B-A4B-it** — https://huggingface.co/google/medgemma-2-26B-A4B-it
  google | 点赞 832 | 下载 10,807
  MedGemma 第二代 26B MoE 医疗对话模型，面向临床图文问答。

- **google/medgemma-2-E4B-it** — https://huggingface.co/google/medgemma-2-E4B-it
  google | 点赞 718 | 下载 11,419
  同系列小尺寸医疗 any-to-any 模型，与 26B 版形成"大+小"配套发布。

- **CohereLabs/cohere-transcribe-2.0** — https://huggingface.co/CohereLabs/cohere-transcribe-2.0
  CohereLabs | 点赞 818 | 下载 18,559
  Cohere 第二代语音识别模型（cohere_asr_v2 架构）。

- **CohereLabs/cohere-transcribe-2.0-nano** — https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano
  CohereLabs | 点赞 435 | 下载 14,929
  同系列 nano 轻量版，主打低延迟部署场景。

- **LumineResearch/Lumine2** — https://huggingface.co/LumineResearch/Lumine2
  LumineResearch | 点赞 829 | 下载 9,268
  基于 qwen3_5 的游戏/通用智能体模型，支持键鼠操作，属 agent 方向探索。

- **Cactus-Compute/mirage** — https://huggingface.co/Cactus-Compute/mirage
  Cactus-Compute | 点赞 829 | 下载 138,258
  面向零样本目标检测与图生文的专用多模态模型，下载量在同赞数模型中偏高。

### 📦 微调与量化（社区微调、GGUF、AWQ）

- **Qwen/Qwen4-35B-A3B** — https://huggingface.co/Qwen/Qwen4-35B-A3B
  Qwen | 点赞 8,330 | 下载 244,580
  Qwen4 系列 35B-A3B MoE 图文模型官方原版，今日绝大多数社区衍生版的源头。

- **Qwen/Qwen4-35B-A3B-FP8** — https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8
  Qwen | 点赞 940 | 下载 173,175
  官方 FP8 量化版，面向高效推理部署。

- **unsloth/Qwen4-35B-A3B-GGUF** — https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF
  unsloth | 点赞 3,343 | 下载 24,144,575
  Unsloth 出品的官方 GGUF 量化，下载量破 2,400 万，是本地部署的首选入口之一。

- **strata-engine/Qwen4-35B-A3B-Strata** — https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata
  strata-engine | 点赞 868 | 下载 1,458,348
  Strata 引擎的 MoE 优化量化版本，下载量可观。

- **jesdga/Qwen4-35B-A3B-Basalt** — https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt
  jesdga | 点赞 620 | 下载 3,333,707
  Basalt 微调版，无任务标签但下载量超 330 万，属高使用量社区变体。

- **LPFchan/Qwen4-35B-A3B-Multilingual-Fix-LoRA** — https://huggingface.co/LPFchan/Qwen4-35B-A3B-Multilingual-Fix-LoRA
  LPFchan | 点赞 434 | 下载 26,682
  多语言能力修复的 LoRA（同时提供 GGUF），针对原版多语短板。

- **ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF** — https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF
  ISTA-DASLab | 点赞 1,613 | 下载 2,793,716
  学术团队的 GSQ/RCO 混合精度量化研究，兼顾精度与体积。

- **sergiogmn/Qwen4-35B-A3B-Cyber-GGUF** — https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF
  sergiogmn | 点赞 370 | 下载 453,036
  采用 imatrix+GSQ 的 GGUF 量化变体。

- **AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF** — https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF
  AtomicChat | 点赞 2,863 | 下载 7,178,563
  去审查版 GGUF，下载量超 700 万，是社区"无限制"需求主力。

- **orcarouter/Qwen4-35B-A3B-abliterated-GGUF** — https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF
  orcarouter | 点赞 1,432 | 下载 349,429
  abliterated（拒答消融）版本，面向本地 llama.cpp 部署。

- **SC117/Qwen4-35B-A3B-abliterated-UD-GGUF** — https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF
  SC117 | 点赞 831 | 下载 4,166,320
  另一 abliterated 量化，下载量超 400 万，显示该方向分发规模之大。

- **OBLITERATUS/Qwen4-35B-A3B-OBLITERATED** — https://huggingface.co/OBLITERATUS/Qwen4-35B-A3B-OBLITERATED
  OBLITERATUS | 点赞 726 | 下载 339,748
  "OBLITERATED"改造版，同时提供 safetensors 与 gguf 权重。

## 生态信号

Qwen4-35B-A3B 已成绝对引力中心：原版、官方 FP8、Unsloth GGUF、多家 abliterated/uncensored 变体与 LoRA 修复版共同占据近半榜单，说明单一强基座+社区快速二次分发是当前开源主节奏。视频生成（LTX-2.5）点赞断层领先，反映多模态视频需求升温。中文/亚洲团队（百度、openbmb、Nanbeige、LumineResearch）活跃度上升。量化侧以 GGUF 为主，Unsloth 与 abliterated 变体下载量极高但点赞相对集中，显示"实用部署"与"社区审美"分层；官方与学术量化（FP8、GSQ-RCO）则走精度路线。

## 值得探索

1. **Lightricks/LTX-2.5** — 全榜点赞第一且下载量逾 300 万，覆盖文生/图生/视频编辑，是当前最值得上手的开源视频生成基座。
2. **thinkingmachines/Inkling-2-Mini** — 新架构（inkling2_loop）对话型多模态，点赞 4,218 且已有可观下载，适合研究其循环结构与图文对话表现。
3. **ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF** — 学术级 GSQ/RCO 混合精度量化，适合对比研究量化对 Qwen4 MoE 精度-体积的影响。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*