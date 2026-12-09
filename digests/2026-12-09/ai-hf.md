# Hugging Face 热门模型日报 2026-12-09

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-09 11:23 UTC

---

# Hugging Face 热门模型日报（2026-12-09）

## 今日速览

本周榜单由 Qwen4-35B-A3B 单一基座引发的“衍生生态爆发”主导：官方原版、FP8、GGUF、无审查与量化变体合计占据 30 个席位中的十余个。Lightricks/LTX-2.5 以 14,843 周点赞断层领先，成为视频生成方向最热模型。头部厂商继续多头并进——Google 推出 medgemma-2 与 cellgemma，Cohere、IBM、PaddlePaddle 则在语音、文档理解、OCR 上各有更新。值得注意的趋势是“消融/无审查变体 + GGUF 量化”形成完整的社区分发链条，下载量普遍远超点赞数。

---

## 热门模型

### 🧠 语言模型（LLM、对话模型、指令微调）

- **Amazon-FMR/Ergo** — https://huggingface.co/Amazon-FMR/Ergo
  Amazon-FMR｜2,801 赞｜35,188 下载
  基于 ergo 架构的对话文本生成模型，高点赞但下载量偏低，属新发布早期话题模型。

- **openbmb/MiniCPM5-15B-A2.5B** — https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B
  openbmb｜1,100 赞｜28,078 下载
  MiniCPM5 系列的 MoE 文本模型（15B 总量、2.5B 激活），主打高效小激活文本生成。

- **google/cellgemma-e4b** — https://huggingface.co/google/cellgemma-e4b
  google｜772 赞｜20,024 下载
  Gemma4 文本系列面向生物学的专用模型，属 gemma4_text 家族。

### 🎨 多模态与生成（图像、视频、音频、文本到X）

- **Qwen/Qwen4-35B-A3B** — https://huggingface.co/Qwen/Qwen4-35B-A3B
  Qwen｜7,239 赞｜185,717 下载
  Qwen4 MoE 多模态基座（apache-2.0），本周一切衍生的源头，点赞居第 1。

- **thinkingmachines/Inkling-2-Mini** — https://huggingface.co/thinkingmachines/Inkling-2-Mini
  thinkingmachines｜4,176 赞｜399,778 下载
  inkling2_loop 架构的多模态对话模型，点赞第 2 高的非 Qwen 系模型。

- **Lightricks/LTX-2.5** — https://huggingface.co/Lightricks/LTX-2.5
  Lightricks｜14,843 赞｜3,158,044 下载
  支持图生/文生/视频生视频的扩散视频模型，本周点赞与下载双料冠军。

- **baidu/Unlimited-SVG** — https://huggingface.co/baidu/Unlimited-SVG
  baidu｜2,895 赞｜33,180 下载
  基于 deepseek_vl_v2 的百度多模态模型，任务标注为 feature-extraction，定位偏 SVG 生成。

- **kandinskylab/Kandinsky-ImageSR-2.0** — https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0
  kandinskylab｜1,291 赞｜11,756 下载
  diffusers 格式的图像超分（image-to-image）模型，Kandinsky 系列新作。

- **LumineResearch/Lumine2** — https://huggingface.co/LumineResearch/Lumine2
  LumineResearch｜680 赞｜7,469 下载
  基于 qwen3_5 的通用游戏 Agent，支持键鼠操作，属多模态智能体方向。

- **google/medgemma-2-26B-A4B-it** — https://huggingface.co/google/medgemma-2-26B-A4B-it
  google｜655 赞｜9,070 下载
  Gemma4 医疗多模态 MoE 指令模型（26B 总/4B 激活）。

- **google/medgemma-2-E4B-it** — https://huggingface.co/google/medgemma-2-E4B-it
  google｜543 赞｜8,424 下载
  medgemma-2 的较小版本，任务标注 any-to-any，覆盖图文输入。

- **GensPI/Vidu-S3** — https://huggingface.co/GensPI/Vidu-S3
  GensPI｜382 赞｜0 下载
  面向 avatar 与视频编辑的图像到视频模型，刚发布尚无下载。

- **CohereLabs/cohere-transcribe-2.0** — https://huggingface.co/CohereLabs/cohere-transcribe-2.0
  CohereLabs｜567 赞｜10,709 下载
  Cohere ASR v2 语音识别模型，本周音频方向代表之一。

- **CohereLabs/cohere-transcribe-2.0-nano** — https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano
  CohereLabs｜291 赞｜8,873 下载
  同系列轻量 ASR 版本，适合低资源部署。

### 🔧 专用模型（代码、数学、医疗、嵌入）

- **ibm-granite/granite-docling-v2-2b** — https://huggingface.co/ibm-granite/granite-docling-v2-2b
  ibm-granite｜938 赞｜20,747 下载
  Granite Docling 2B 文档理解多模态模型，面向文档解析场景。

- **PaddlePaddle/PaddleOCR-VL-1.8** — https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8
  PaddlePaddle｜637 赞｜41,537 下载
  基于 ERNIE4.5 的 OCR 视觉语言模型更新，下载量在专用模型中靠前。

- **black-forest-labs/flung-8b** — https://huggingface.co/black-forest-labs/flung-8b
  black-forest-labs｜427 赞｜3,656 下载
  “language-flow” 架构的 8B 特征抽取模型，BFL 在图像之外的新探索。

> 注：medgemma-2 两版同时具备医疗专属性，因任务标签含 image-text-to-text / any-to-any，归入多模态分类。

### 📦 微调与量化（社区微调、GGUF、AWQ）

- **unsloth/Qwen4-35B-A3B-GGUF** — https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF
  unsloth｜2,831 赞｜19,657,794 下载
  unsloth 官方 GGUF 量化，下载量全榜最高，是 Qwen4 本地部署的主要入口。

- **SC117/Qwen4-35B-A3B-abliterated-UD-GGUF** — https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF
  SC117｜542 赞｜2,935,089 下载
  消融（abliterated）版的 UD 量化 GGUF，下载量位列前茅。

- **jesdga/Qwen4-35B-A3B-Basalt** — https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt
  jesdga｜409 赞｜2,638,902 下载
  基于 Qwen4 的 Basalt MoE 微调，下载量显著高于点赞，社区采用度高。

- **AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF** — https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF
  AtomicChat｜1,875 赞｜5,282,855 下载
  无审查 GGUF 变体，点赞第 4，下载破 500 万。

- **strata-engine/Qwen4-35B-A3B-Strata** — https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata
  strata-engine｜661 赞｜1,178,393 下载
  采用 Strata 方法的 GGUF MoE 微调版本。

- **ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF** — https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF
  ISTA-DASLab｜1,148 赞｜1,597,387 下载
  GSQ + RCO 混合精度量化研究，学术机构出品的量化方法示范。

- **orcarouter/Qwen4-35B-A3B-abliterated-GGUF** — https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF
  orcarouter｜1,063 赞｜298,712 下载
  面向本地部署的消融 GGUF 变体。

- **Qwen/Qwen4-35B-A3B-FP8** — https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8
  Qwen｜765 赞｜141,511 下载
  官方 FP8 量化版本，base_model 指向原版，属官方配套发布。

- **OpenUncensored/Qwen4-35B-A3B-Uncensored** — https://huggingface.co/OpenUncensored/Qwen4-35B-A3B-Uncensored
  OpenUncensored｜564 赞｜9,613 下载
  无审查非量化 safetensors 版，发布时间较早。

- **OBLITERATUS/Qwen4-35B-A3B-OBLITERATED** — https://huggingface.co/OBLITERATUS/Qwen4-35B-A3B-OBLITERATED
  OBLITERATUS｜558 赞｜214,930 下载
  同时提供 safetensors 与 GGUF 的消融微调版。

- **SC117/Qwen4-35B-A3B-abliterated-Strata** — https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-Strata
  SC117｜390 赞｜405,601 下载
  Strata-v1.2 / q4-lite 的消融量化组合版。

- **sliderforthewin/Looped-Qwen4-35B-A3B** — https://huggingface.co/sliderforthewin/Looped-Qwen4-35B-A3B
  sliderforthewin｜383 赞｜0 下载
  基于 looped-transformer / 循环深度的实验性改造，暂无下载，研究价值高于实用。

- **sergiogmn/Qwen4-35B-A3B-Cyber-GGUF** — https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF
  sergiogmn｜130 赞｜59,929 下载
  面向网络安全的 imatrix 量化 GGUF，属垂直领域微调。

---

## 生态信号

本周生态高度集中于 Qwen4-35B-A3B：官方原版、FP8 与至少 12 个社区衍生（GGUF、消融、Strata、Basalt、无审查）占榜过半，形成“一次基座发布、全链条分发”的典型模式。家族层面，Gemma4 凭 medgemma-2 与 cellgemma 多点落地，Qwen 与 Gemma 两大家族并行扩张。开源权重仍是热榜绝对主体，未见闭源 API 模型的身影。量化活动异常活跃：unsloth 的 GGUF 下载近 2000 万，Jesdga Basalt、SC117 消融版均破百万，且“消融 + UD/Strata/q4-lite 量化”组合成为社区标准玩法；ISTA-DASLab 的 GSQ-RCO 则代表更学术化的混合精度量化方向。

---

## 值得探索

1. **Qwen/Qwen4-35B-A3B 官方原版**（https://huggingface.co/Qwen/Qwen4-35B-A3B）—— 所有热榜衍生的源头，apache-2.0 授权、MoE 多模态，想理解本周生态必须先看它；配套 FP8 版便于高效推理。

2. **unsloth/Qwen4-35B-A3B-GGUF**（https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF）—— 全榜下载第一（约 1966 万），本地部署最实际的选择，也是对比量化质量与速度的基准。

3. **ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF**（https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF）—— 混合精度 GSQ/RCO 量化，适合研究量化方法在不牺牲多模态能力前提下的精度权衡。

> 另：**sliderforthewin/Looped-Qwen4-35B-A3B**（https://huggingface.co/sliderforthewin/Looped-Qwen4-35B-A3B）虽零下载，但循环深度改造对架构研究有探索价值。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*