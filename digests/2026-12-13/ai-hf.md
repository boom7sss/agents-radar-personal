# Hugging Face 热门模型日报 2026-12-13

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-13 13:28 UTC

---

# Hugging Face 热门模型日报（2026-12-13）

## 今日速览

- **LTX-2.5 以 15,405 周点赞断层领跑全榜**，视频生成成为今日最热赛道；Qwen4-35B-A3B 以 9,089 点赞稳居基座模型第一，并催生榜单中近三分之一的衍生量化版本。
- **Qwen4 家族形成“一枝多花”格局**：原模型 + 6 个社区 GGUF（unsloth、ISTA-DASLab、AtomicChat、SC117、sergiogmn、orcarouter、strata-engine、jesdga），其中 unsloth 版本下载量达 2,846 万，为全榜最高。
- 量化生态是热度与下载量的主要来源：ISTA-DASLab 的 GSQ-RCO 混合精度版本下载超 400 万，SC117 的 abliterated 版本下载超 560 万。
- 非 Qwen 方向亮点分散：Ideogram-4.6 双版本、Cohere 转写双版本、thinkingmachines 的 Inkling-2-Mini 系列、facebook 的脑解码与 3D 重建模型，显示多模态与科学专用模型持续活跃。

## 热门模型

### 🧠 语言模型（LLM、对话、指令微调）

| 模型 | 作者 | 点赞 | 下载 | 一句话说明 |
|---|---|---|---|---|
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 9,089 | 290,818 | 阿里 Qwen4 MoE 图文基座，Apache-2.0 授权，今日全榜点赞第二、衍生生态的源头。 |
| [Nanbeige/Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B) | Nanbeige | 1,228 | 10,420 | 3B 小体量通用生成模型，以轻量规格获得关注。 |
| [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo) | Amazon-FMR | 3,101 | 51,784 | 对话式文本生成模型，Amazon 研究侧新发布。 |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 4,329 | 468,384 | Inkling-2 循环架构 MoE 的对话版本，点赞高居全榜第三。 |
| [thinkingmachines/Inkling-2-Mini-Base](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base) | thinkingmachines | 240 | 3,052 | 同系列基座版，面向二次微调。 |
| [BILGEM-AI/Bilge-9B-base](https://huggingface.co/BILGEM-AI/Bilge-9B-base) | BILGEM-AI | 330 | 3,366 | 基于 Qwen3 的 9B 基座模型，土耳其 BİLGEM 出品。 |

### 🎨 多模态与生成（图像、视频、音频、文本到 X）

| 模型 | 作者 | 点赞 | 下载 | 一句话说明 |
|---|---|---|---|---|
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 15,405 | 3,179,986 | 统一图/文/视频到视频的扩散模型，今日点赞与下载双料冠军。 |
| [ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) | ideogram-ai | 951 | 6,432 | 图像编辑与文生图扩散模型，dev 版走 diffusers 路线。 |
| [ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) | ideogram-ai | 759 | 267,159 | 同一模型的 ComfyUI 单文件版，下载量显著更高，体现工作流集成需求。 |
| [GensPI/Vidu-S3](https://huggingface.co/GensPI/Vidu-S3) | GensPI | 629 | 0 | 数字人/视频编辑模型，下载为 0 但上榜，属新发布预热阶段。 |
| [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) | baidu | 3,213 | 40,463 | 基于 deepseek_vl_v2 的 SVG 生成/特征模型，百度出品。 |
| [CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | CohereLabs | 928 | 26,424 | Cohere 第二代语音转写模型。 |
| [CohereLabs/cohere-transcribe-2.0-nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) | CohereLabs | 488 | 20,163 | 同系列轻量版，与主版本同步上榜。 |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 505 | 3,428 | 文本到音乐/歌曲生成模型。 |
| [google/magenta-realtime-3](https://huggingface.co/google/magenta-realtime-3) | google | 412 | 14,969 | TFLite 实时音频到音频模型，附 arXiv:2508.04651。 |
| [LumineResearch/Lumine2](https://huggingface.co/LumineResearch/Lumine2) | LumineResearch | 892 | 13,049 | 基于 qwen3_5 的通用游戏智能体（键鼠操作）。 |
| [Cactus-Compute/mirage](https://huggingface.co/Cactus-Compute/mirage) | Cactus-Compute | 881 | 142,557 | 图文理解 + 零样本目标检测的多模态模型。 |

### 🔧 专用模型（科学、机器人与 GUI 智能体、3D、嵌入）

| 模型 | 作者 | 点赞 | 下载 | 一句话说明 |
|---|---|---|---|---|
| [facebook/universal-brain-base](https://huggingface.co/facebook/universal-brain-base) | facebook | 340 | 35,262 | 面向 EEG/fMRI 的脑解码基座，科研专用。 |
| [facebook/grog3d](https://huggingface.co/facebook/grog3d) | facebook | 255 | 572 | 稀疏视角 3D 场景重建模型。 |
| [SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B) | SteelmanLabs | 219 | 944 | 0.8B 浏览器/GUI 操作型 VLA 智能体。 |
| [weightspacelabs/theta-3B](https://huggingface.co/weightspacelabs/theta-3B) | weightspacelabs | 393 | 4,009 | 3B 模型嵌入/基座模型，探索模型表征方向。 |

### 📦 微调与量化（社区微调、GGUF、混合精度）

| 模型 | 作者 | 点赞 | 下载 | 一句话说明 |
|---|---|---|---|---|
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 3,666 | 28,462,711 | 全榜下载第一，Qwen4 的标准 GGUF 分发入口。 |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 3,360 | 10,046,735 | 去审查变体，下载破千万。 |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 1,997 | 4,099,129 | GSQ-RCO 混合精度量化，学术实验室方案受广泛采用。 |
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 1,053 | 5,609,525 | abliterated + UD 量化组合。 |
| [orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF) | orcarouter | 1,584 | 428,154 | 面向本地 llama.cpp 的 abliterated 量化版。 |
| [strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) | strata-engine | 935 | 1,772,063 | Strata 优化格式的 MoE 分布版。 |
| [jesdga/Qwen4-35B-A3B-Basalt](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt) | jesdga | 720 | 3,858,702 | Basalt 微调版，下载近 400 万。 |
| [sergiogmn/Qwen4-35B-A3B-Cyber-GGUF](https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF) | sergiogmn | 440 | 863,786 | imatrix + gsq 的网络安全方向量化微调。 |
| [ukisai/Swift-Qwen4-35B-A3B](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B) | ukisai | 353 | 2,184 | 社区轻量微调版，下载尚在早期。 |

## 生态信号

今日最明显的信号是**单一基座的放大效应**：Qwen4-35B-A3B 一个模型撑起约三分之一的榜单，覆盖官方发布、标准 GGUF、混合精度量化、去审查变体和多方向微调。量化已从“附庸”变成主要分发形态——下载量前列几乎全部是 GGUF/优化格式，说明本地推理需求强劲。视频方面 LTX-2.5 的高热度表明开源视频生成正在成为与图像生成并行的主赛道；Ideogram 同时上架 diffusers 版与 ComfyUI 单文件版，反映工作流集成正被厂商主动适配。非 Qwen 方向呈现“小而专”的分布：Cohere 转写、facebook 脑解码与 3D 重建、thinkingmachines 的 Inkling 循环架构，均显示开源权重在科研与垂类任务上保持活力，未出现明显向闭源倾斜的迹象。

## 值得探索

1. **[ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)** — 400 万+下载的混合精度量化，是研究量化损失与部署成本平衡的良好样本，且标签明确标注 gsq/rco/mixed-precision，便于复现对比。
2. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — 今日热度最高的模型，统一的图/文/视频到视频能力与 300 万级下载，适合评估开源视频编辑的实际可用性。
3. **[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)** — 采用 inkling2_loop 循环架构的对话 MoE，点赞 4,329 且非 Qwen 血统，值得研究其架构取舍与推理效率。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*