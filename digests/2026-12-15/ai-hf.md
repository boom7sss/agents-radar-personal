# Hugging Face 热门模型日报 2026-12-15

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-15 10:58 UTC

---

# Hugging Face 热门模型日报
**日期：2026-12-15 | 数据源：Hugging Face Hub 周点赞榜 Top 30**

---

## 今日速览
本周榜单由 Qwen4-35B-A3B 生态主导：一个基座衍生出多达 10 个 GGUF、消融、量化与微调版本，其中 unsloth 的 GGUF 版本下载量已达 30.4M。视频生成模型 Lightricks LTX-2.5 以 15,671 点赞居全榜首位，是多模态生成板块的最大亮点。DeepSeek-V4.1-Flash-1214 发布即获 2,493 点赞，但下载量显示为 0，热度仍处于观察阶段，尚未转化为实际使用。Uncensored 与 abliterated 系列继续在下载量上表现出实际使用热度，AtomicChat 的消融版下载达 11.15M，居本榜最高。

---

## 热门模型

### 🧠 语言模型（LLM、对话、指令微调）

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 9,744 | 313,071 |
| [Nanbeige/Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B) | Nanbeige | 1,530 | 12,974 |
| [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo) | Amazon-FMR | 3,179 | 54,345 |
| [BILGEM-AI/Bilge-9B-base](https://huggingface.co/BILGEM-AI/Bilge-9B-base) | BILGEM-AI | 492 | 4,685 |

- **Qwen4-35B-A3B** — MoE 架构的 Qwen4 基座，Apache-2.0 许可；它是全榜生态的核心，本周几乎所有衍生模型都基于它。
- **Nanbeige4.3-3B** — 3B 规模轻量文本生成模型，主打小尺寸部署场景。
- **Ergo** — Amazon-FMR 的对话型生成模型，点赞数排在全榜第六、语言模型板块第二，说明企业发布的开源模型已具备较高人气。
- **Bilge-9B-base** — 基于 qwen3 的 9B 基座，来自土耳其 BİLGEM，属于区域语言社区的代表性贡献。

---

### 🎨 多模态与生成（图像、视频、音频、文本到 X）

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 15,671 | 3,258,686 |
| [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 2,493 | 0 |
| [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) | baidu | 3,313 | 41,802 |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 4,447 | 486,022 |
| [ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) | ideogram-ai | 1,136 | 7,358 |
| [ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) | ideogram-ai | 960 | 352,488 |
| [CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | CohereLabs | 1,050 | 29,947 |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 773 | 5,367 |
| [GensPI/Vidu-S3](https://huggingface.co/GensPI/Vidu-S3) | GensPI | 715 | 0 |
| [google/magenta-realtime-3](https://huggingface.co/google/magenta-realtime-3) | google | 531 | 17,995 |
| [thinkingmachines/Inkling-2-Mini-Base](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base) | thinkingmachines | 383 | 4,565 |
| [facebook/grog3d](https://huggingface.co/facebook/grog3d) | facebook | 334 | 674 |

- **LTX-2.5** — Lightricks 的图像到视频、文生视频模型，支持 vid2vid 与 image-text-to-video；以 15,671 点赞居全榜首位，且下载数超过 325 万，人气与使用量同步增长。
- **DeepSeek-V4.1-Flash-1214** — DeepSeek 的影像文本模型；发布首周点赞 2,493，但下载量为 0，可能受权重开放时间或发布流程限制。
- **Unlimited-SVG** — 百度基于 deepseek_vl_v2 构建，从标签看面向矢量图形生成与特征提取。
- **Inkling-2-Mini / Inkling-2-Mini-Base** — thinkingmachines 同一产品线的对话版与基础版，采用 inkling2_loop 架构与 MoE；对话版点赞 4,447、下载 48.6 万，基础版流量明显更低。
- **Ideogram-4.6-dev / -Comfy** — 同源的 diffusers 版与 ComfyUI 单文件版；Comfy 版下载数为 352,488，远超 diffusers 版，说明工作流格式（ComfyUI）是图像编辑模型的真实入口。
- **cohere-transcribe-2.0** — CohereLabs 的 ASR 模型；语音识别板块中它是最具企业背景的发布。
- **ACE-Music-V1-Flash / magenta-realtime-3** — 音乐生成与实时音频两个方向；Google 的 magenta-realtime-3 使用 tflite，偏向端侧和实时推理。
- **Vidu-S3** — 面向头像和视频编辑的图生视频模型；下载量为 0，属于刚发布、尚未给出明确权重的状态。
- **facebook/grog3d** — 稀疏视角 3D 场景重建模型，属于榜单中较冷门但技术方向明确的条目。

---

### 🔧 专用模型（3D、机器人、脑信号、嵌入、基础模型）

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [facebook/universal-brain-base](https://huggingface.co/facebook/universal-brain-base) | facebook | 436 | 41,037 |
| [SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B) | SteelmanLabs | 404 | 1,250 |
| [weightspacelabs/theta-3B](https://huggingface.co/weightspacelabs/theta-3B) | weightspacelabs | 482 | 4,242 |
| [Cloudflare/clef-2](https://huggingface.co/Cloudflare/clef-2) | Cloudflare | 342 | 1,537 |

**说明：** 本榜中并无传统意义上的代码、数学或医疗专用模型，下列条目来自「专用/非通用」方向。

- **universal-brain-base** — Facebook 面向 EEG、fMRI 的脑解码基础模型；任务类型未标注，下载量 41,037，在科研类模型中表现突出。
- **Dexter-1-0.8B** — 0.8B 的 GUI 代理、浏览器操作与 VLA 模型，属于 computer-use 方向的小参数尝试。
- **theta-3B** — weightspacelabs 的 foundation-model、model-embedding 模型。
- **clef-2** — Cloudflare 基于 qwen4_moe 构建的图像文本模型，也是云厂商介入开源权重的一例。

---

### 📦 微调与量化（社区微调、GGUF、AWQ）

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 3,919 | 30,442,817 |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 3,698 | 11,152,849 |
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 1,237 | 6,274,954 |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,201 | 4,500,767 |
| [jesdga/Qwen4-35B-A3B-Basalt](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt) | jesdga | 820 | 4,030,911 |
| [strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) | strata-engine | 1,077 | 1,922,010 |
| [sergiogmn/Qwen4-35B-A3B-Cyber-GGUF](https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF) | sergiogmn | 538 | 1,071,201 |
| [orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF) | orcarouter | 1,671 | 447,540 |
| [shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB](https://huggingface.co/shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB) | shinmegamiboson | 345 | 101,865 |
| [ukisai/Swift-Qwen4-35B-A3B](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B) | ukisai | 510 | 3,300 |

- **unsloth GGUF** — 主流社区量化版，下载 30.4M，为全榜最高，已成为 Qwen4 MoE 的事实标准分发包。
- **AtomicChat Uncensored-GGUF** — 去审查版本，下载 11.15M；点赞 3,698 说明「无限制」方向有稳定受众。
- **SC117 abliterated-UD-GGUF / orcarouter abliterated-GGUF** — 同一消融方向的两种量化实现，说明消融（abliteration）已形成独立细分品类。
- **ISTA-DASLab GSQ-RCO-GGUF** — ISTA 实验室的混合精度、GSQ 量化方案，属学术机构对量化方法的正式发布，点赞 2,201，学术发布的点赞相当高。
- **Basalt / Strata** — 两家第三方整包再分发版，下载分别达到 403 万与 192 万，说明对基座进行「重新打包与命名」已成为一条独立的分发赛道。
- **Cyber-GGUF / LookAtMyQuant** — 分别面向网安定向微调与超低比特量化（文件名标注 10.6GB 量级），量化压缩比竞争仍在继续。
- **Swift-Qwen4-35B-A3B** — transformers 格式的轻量微调版，下载仅 3,300，热度尚未转化为使用。

---

## 生态信号
Qwen4-35B-A3B 是本周绝对赢家：它的 MoE、Apache-2.0 基座吸引了 unsloth、AtomicChat、ISTA-DASLab 等十余家二次发布，下载量总和占据榜单的绝大部分，其生态已超过单一模型本身。开源权重主导趋势明显：DeepSeek、Lightricks、Cohere、Google、Facebook、Amazon、Cloudflare 等均以开放权重进入榜单，但关注度与转化率并不同步，DeepSeek-V4.1-Flash 点赞 2,493 而下载为 0，说明热度尚未转化为下载。量化竞争焦点从「能不能跑」转向「压得多小」；Qwen4 MoE 的 10.6GB 版本与 GSQ 混合精度方案同台，abliterated、uncensored 已形成稳定的长尾使用量。图像编辑领域出现明显格式倾向：Ideogram Comfy 单文件版下载量是对应 diffusers 版的 48 倍。

---

## 值得探索

1. **Lightricks/LTX-2.5** — [链接](https://huggingface.co/Lightricks/LTX-2.5)
   榜单第一，点赞 15,671 且下载 326 万，同时覆盖图生视频、文生视频、视频到视频与图像文本到视频；一周内点赞与下载同步增长，是本周效果最扎实的开源视频生成发布，适合作为视频生成基线。

2. **unsloth/Qwen4-35B-A3B-GGUF** — [链接](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)
   下载 30.4M，是全榜使用量最高的分发包。若要在本地运行 Qwen4 MoE 生态，它是投入产出比最高的入口；同生态可纵向对照 ISTA-DASLab 的 GSQ 混合精度版与 shinmegamiboson 的 10.6GB 版本做压缩比评测。

3. **unsloth/Qwen4-35B-A3B-GGUF** 之外的 **ISTA-DASLab Qwen4-35B-A3B-GSQ-RCO-GGUF** — [链接](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)
   学术机构发布的 GSQ、混合精度方案，点赞 2,201、下载 450 万；相较社区量化版，它的方法可复现性更高，适合研究低比特 MoE 的精度损失与参数分配。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*