# Hugging Face 热门模型日报 2026-12-16

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-16 11:44 UTC

---

# Hugging Face 热门模型日报（2026-12-16）

## 今日速览

今日趋势榜由 **Qwen4-35B-A3B** 一款模型全面主导：原版、GGUF 量化、非审查微调、abliterated 变体共同占据榜单多个位置，衍生版本合计下载量达数千万级。**Lightricks/LTX-2.5** 以 15,860 点赞成为榜单最热，标志视频生成模型已进入高关注度主流。DeepSeek 新一代 **V4.1-Flash-1214** 发布即上榜（3,053 点赞），并迅速出现 unsloth GGUF 与非审查微调，显示生态跟进速度极快。**thinkingmachines/Inkling-2-Mini** 以 4,524 点赞成为对话模型中的新亮点。音频/语音赛道（Cohere 转写、Magenta 实时音频、ACE-Music）同步升温，模态覆盖面持续扩大。

---

## 热门模型

### 🧠 语言模型（LLM、对话、指令微调）

| 模型 | 作者 | 点赞 | 下载 | 说明 |
|---|---|---|---|---|
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 10,039 | 331,870 | Apache-2.0 的 qwen4_moe 多模态基座，榜单最热原版权重，是整个 Qwen4 衍生生态的源头。 |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 4,524 | 499,565 | inkling2_loop 架构的对话模型（多模态），高点赞+高下载，是新架构家族的对话端点。 |
| [Nanbeige/Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B) | Nanbeige | 1,617 | 14,787 | 3B 级轻量 text-generation LLM，小尺寸+稳定口碑使其在榜单保持热度。 |
| [BILGEM-AI/Bilge-9B-base](https://huggingface.co/BILGEM-AI/Bilge-9B-base) | BILGEM-AI | 560 | 6,670 | 基于 qwen3 的 9B 土耳其语向基座模型，区域语言模型代表。 |
| [thinkingmachines/Inkling-2-Mini-Base](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base) | thinkingmachines | 470 | 5,783 | Inkling-2 的 Base 版本，MoE 结构，供社区微调使用。 |
| [ukisai/Swift-Qwen4-35B-A3B](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B) | ukisai | 596 | 4,050 | Qwen4-35B-A3B 的社区微调版本。 |
| [Cloudflare/clef-2](https://huggingface.co/Cloudflare/clef-2) | Cloudflare | 429 | 2,170 | 基于 qwen4_moe 的 clef 系列模型，官方厂商入场微调。 |
| [fishaudio/realtime1-mini-thinker](https://huggingface.co/fishaudio/realtime1-mini-thinker) | fishaudio | 229 | 638 | fish_omni 实时语音智能体模型（audio-text-to-text），下载量低但方向新鲜。 |

### 🎨 多模态与生成（图像、视频、音频、文本到X）

| 模型 | 作者 | 点赞 | 下载 | 说明 |
|---|---|---|---|---|
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 15,860 | 3,327,061 | 今日点赞第一，支持图/文/视频到视频的扩散单文件模型，视频生成最大热点。 |
| [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 3,053 | 22,018 | DeepSeek 新一代 Flash 多模态模型，发布即进趋势榜。 |
| [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) | baidu | 3,396 | 44,080 | 基于 deepseek_vl_v2 的 SVG 生成模型，高频点赞的垂直多模态方向。 |
| [ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) | ideogram-ai | 1,248 | 7,989 | Ideogram 4.6 开发版图像编辑/文生图模型（diffusers）。 |
| [CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | CohereLabs | 1,117 | 33,259 | cohere_asr_v2 架构语音转写模型，ASR 赛道新版本。 |
| [ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) | ideogram-ai | 1,076 | 384,341 | Ideogram 4.6 的 ComfyUI 单文件封装，下载量远超原版。 |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 916 | 6,745 | 歌曲级音乐生成模型（text-to-audio）。 |
| [google/magenta-realtime-3](https://huggingface.co/google/magenta-realtime-3) | google | 601 | 19,452 | Google Magenta 实时音频模型，TFLite 格式，附 arXiv:2508.04651。 |
| [facebook/grog3d](https://huggingface.co/facebook/grog3d) | facebook | 422 | 746 | 稀疏视角 3D 场景重建（image-to-3d），研究向模型。 |

### 🔧 专用模型（代码、数学、医疗、嵌入）

| 模型 | 作者 | 点赞 | 下载 | 说明 |
|---|---|---|---|---|
| [SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B) | SteelmanLabs | 519 | 1,572 | 0.8B 的 computer use / 浏览器 / GUI 智能体与 VLA 模型（robotics 标签）。 |
| [facebook/universal-brain-base](https://huggingface.co/facebook/universal-brain-base) | facebook | 508 | 44,496 | 脑解码（EEG/fMRI）基座模型，非语言任务的科学计算方向。 |

### 📦 微调与量化（社区微调、GGUF、AWQ）

| 模型 | 作者 | 点赞 | 下载 | 说明 |
|---|---|---|---|---|
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,073 | 31,858,394 | 榜单下载量最高（逾 3,100 万），官方 Qwen4 MoE 的主流 GGUF 分发。 |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 3,926 | 12,116,254 | 非审查版 Qwen4 GGUF，下载量破千万，反映本地部署的强劲需求。 |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,310 | 4,766,974 | 混合精度 GSQ-RCO 量化方法，学术实验室的量化研究产出。 |
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 1,348 | 6,740,275 | abliterated 非审查 GGUF，UD 量化，下载量近 700 万。 |
| [strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) | strata-engine | 1,157 | 2,022,576 | strata 定制量化/微调版本，下载量超 200 万。 |
| [jesdga/Qwen4-35B-A3B-Basalt](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt) | jesdga | 884 | 4,162,992 | Basalt 量化版本，下载量逾 400 万。 |
| [sergiogmn/Qwen4-35B-A3B-Cyber-GGUF](https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF) | sergiogmn | 609 | 1,241,772 | imatrix + GSQ 量化的 Cyber 变体。 |
| [shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB](https://huggingface.co/shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB) | shinmegamiboson | 422 | 107,592 | trellis 量化的 10.6GB 压缩版，主打极致体积。 |
| [OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored](https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored) | OpenUncensored | 426 | 1,966 | DeepSeek V4.1 Flash 的非审查微调。 |
| [AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF](https://huggingface.co/AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF) | AtomicChat | 378 | 20,800 | 非审查 + GSQ-RCO GGUF 组合版本。 |
| [unsloth/DeepSeek-V4.1-Flash-1214-GGUF](https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF) | unsloth | 296 | 32,508 | unsloth 为 DeepSeek V4.1 Flash 提供的主流 GGUF 分发。 |

---

## 生态信号

今日榜单呈现罕见的单点聚焦：**Qwen4-35B-A3B 生态**占据 30 席中的 14 席，其量化分发（unsloth 3,185 万下载、AtomicChat 1,211 万、SC117 674 万）远超原版权重，说明**本地推理需求已压倒云端调用**。量化技术进入"比拼花式"阶段——GSQ-RCO、abliterated、UD、trellis、imatrix 等混合精度方案同台竞技，ISTA-DASLab 等学术实验室也直接发布量化成果。非审查/abliterated 微调形成独立增长带，反映用户对权重可改造性的重视。DeepSeek V4.1-Flash 发布后数日内出现 GGUF 与非审查变体，**开源权重的生态跟进周期已压缩到数天**。多模态侧，LTX-2.5 视频生成登顶、Inkling-2 新架构崛起，Moe+多模态成为新基座标配。

---

## 值得探索

1. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — 今日点赞冠军（15,860），同时支持图/文/视频到视频，单文件扩散格式便于集成，是视频生成赛道当前最具代表性的开源权重。

2. **[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)** — 4,524 点赞 / 50 万下载，`inkling2_loop` 是榜单中唯一的新架构家族（非 Qwen4 衍生），值得研究其循环结构在对话与多模态上的设计取舍。

3. **[unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)** — 3,185 万下载的绝对量化基础设施，若要在本地运行 MoE 多模态模型，这是起点；可与 ISTA-DASLab 的 GSQ-RCO 混合精度版本对比体积/质量权衡。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*