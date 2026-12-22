# Hugging Face 热门模型日报 2026-12-22

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-22 17:35 UTC

---

# Hugging Face 热门模型日报（2026-12-22）

## 今日速览

本日榜单单由 **Qwen4-35B-A3B** 这一基础模型引发关注：其原版获得 11,223 个点赞，另外 5 个衍生版本（GGUF 和量化版本）合计点赞超过 1.2 万，下载总量接近 6500 万，因而构成榜单中最大的单一模型系列。同时，**Lightricks/LTX-2.5** 以 16,773 个点赞位居榜首，显示视频生成仍是社区点赞热情最高的领域。**DeepSeek-V4.1-Flash-1214** 的原版和 GGUF 版本同步上榜，**Muse-Glimmer-1.5-30B** 则同时出现官方版本、unsloth GGUF 版和社区量化版，说明“模型发布后立即出现量化版本”的流程已经标准化。榜单中约半数属于 GGUF 或量化派生版本，由此可以看到生态重心正从“权重发布”转向“可本地部署的权重”。

## 热门模型

### 🧠 语言模型（LLM、对话模型、指令微调）

| 模型 | 作者 | 点赞 | 下载 | 说明 |
|---|---|---|---|---|
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 11,223 | 475,674 | 本日点赞最高的原生模型，MoE 架构、Apache-2.0 许可，是整个榜单内容量最高、传播最广的模型系列，并带动 5 个衍生版本上榜 |
| [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 4,654 | 152,991 | DeepSeek V4.1 的 Flash 轻量版，可处理 image-text-to-text，凭借官方权重和较大的下载量进入榜单 |
| [nvidia/Nemotron-Labs-Cascade-3-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) | nvidia | 808 | 11,344 | NVIDIA 的 Cascade-3 MoE 文本生成模型，来自大厂的 30B 级别的 A3B 存档，受到关注但点赞与下载量都较小 |
| [GeneralReasoning/Relic-Y2K-20B-Chat](https://huggingface.co/GeneralReasoning/Relic-Y2K-20B-Chat) | GeneralReasoning | 397 | 2,840 | 基于 Qwen3 的 20B 聊天模型，下载量极低（2,840）却获得近 400 个点赞，是典型的靠社区口碑获得关注的小型发布 |
| [nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4) | nvidia | 504 | 4,466 | Nemotron 3.5 决策模型，以 NVFP4 量化形式发布，面向 vLLM 部署，反映 4 位量化方案开始出现在官方权重中 |
| [HuggingFaceSwarms/SmolSwarm-9B](https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B) | HuggingFaceSwarms | 337 | 1,977 | 基于 qwen3_5 的 9B 小模型，下载量极低，属于平台方的小规模实验性发布 |

### 🎨 多模态与生成（图像、视频、音频、文本到 X）

| 模型 | 作者 | 点赞 | 下载 | 说明 |
|---|---|---|---|---|
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 16,773 | 3,546,168 | 本日点赞第一，单文件 diffusion，支持图生视频、文生视频、视频转视频和多模态输入视频生成，是该领域关注度最高的发布 |
| [black-forest-labs/flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy) | black-forest-labs | 5,529 | 1,044,155 | Flux 第三代的 ComfyUI 单文件版本，提供图像生成与编辑，官方直接面向 Comfy 生态发布 |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 4,686 | 17,052,958 | 本日下载量最高（17.0M），是 Qwen4 的无审查 GGUF 版本，说明去除限制（去审查）的量化版本是下载实际增长最快的品类 |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,646 | 6,607,911 | 学术团队采用的 GSQ+RCO 混合精度量化方法，下载量很高，显示量化方法本身已经受到关注 |
| [mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | mistralai | 2,338 | 29,753 | Mistral 的 95B-A7B 稀疏 MoE 预览版，支持 image-text-to-text 和 vLLM，英法双语，属于榜单头部的大参数预览模型 |
| [ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) | ideogram-ai | 1,561 | 530,558 | Ideogram 4.6 dev 版，提供 ComfyUI 单文件和图像编辑功能，延续厂商为 Comfy 生态提供较多工具的发布风格 |
| [meta-models/Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | meta-models | 1,436 | 36,579 | Meta 的 Muse-Glimmer 1.5 30B，支持多模态对话，其 GGUF 版本同日上榜 |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 1,349 | 13,505 | 歌曲级音乐生成模型（text-to-audio），是榜单中少见的音频生成发布 |
| [mistralai/NemoChonk-Flash-422B-A24B-Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview) | mistralai | 845 | 7,771 | Mistral 的 422B-A24B 超大稀疏 MoE 预览版，下载量仅有 7,771，属于概念验证性质的发布 |
| [apple/FLiTo](https://huggingface.co/apple/FLiTo) | apple | 820 | 68,196 | 图生 3D 模型，输出 Gaussian Splatting，并提供 MLX 版本，是 Apple 端的 3D 生成项目 |
| [Sandflow/dust-research-v1-9b](https://huggingface.co/Sandflow/dust-research-v1-9b) | Sandflow | 486 | 4,215 | 基于 qwen3_5 的 9B 研究型模型，支持图像输入与 image-to-3d，规模小但具备多模态 3D 能力 |
| [naklecha/caramel-2](https://huggingface.co/naklecha/caramel-2) | naklecha | 438 | 6,879 | MLX 版文本转语音模型，属于本地语音方向的小规模发布 |
| [Comfy-Org/Comfy-Tatami](https://huggingface.co/Comfy-Org/Comfy-Tatami) | Comfy-Org | 339 | 597,470 | 基于 Qwen-Image-Edit-2509 微调的 ComfyUI 图像编辑单文件，官方团队面向 Comfy 的适配 |
| [DataifyResearch/Minimax-h3_Singularity_V3](https://huggingface.co/DataifyResearch/Minimax-h3_Singularity_V3) | DataifyResearch | 267 | 387,899 | 参考图转视频，支持音视频生成，下载量高但点赞少，属于小众但实际使用量较大的发布 |

### 🔧 专用模型（代码、数学、医疗、嵌入）

| 模型 | 作者 | 点赞 | 下载 | 说明 |
|---|---|---|---|---|
| [banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF](https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF) | banyohavlusu23 | 649 | 791,937 | Qwen4-35B-A3B 的编码蒸馏 GGUF 版本，面向代码任务，个人作者获得近 80 万下载，是榜单中最不像微调但表现突出的条目 |

> 注：本日榜单中没有明文标注为数学、医疗、嵌入任务的模型；LoyalAI/loyal-6gb 的标签虽含 tool-use，但其任务归类于文本生成，因此它仍被列入“微调与量化”分类。

### 📦 微调与量化（社区微调、GGUF、AWQ 及同类）

| 模型 | 作者 | 点赞 | 下载 | 说明 |
|---|---|---|---|---|
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,586 | 41,164,875 | 本日下载冠军（41.2M），由 unsloth 将 Qwen4 转为 GGUF 量化，直观体现“权重发布后很快被量化、并由 GGUF 版本承接实际下载” |
| [unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF) | unsloth | 429 | 2,649,940 | Mistral 95B 稀疏预览版的 GGUF 版本，下载量 2.6M，证明预览版也有本地部署需求 |
| [AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF) | AtomicChat | 774 | 2,160,199 | Muse-Glimmer 的去审查 GGUF 版本，使用 imatrix、gsq、rco 和混合精度量化 |
| [unsloth/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) | unsloth | 694 | 2,018,639 | Muse-Glimmer 1.5 的官方生态 GGUF 版本，2.0M 下载，与去审查版形成直接对比 |
| [unsloth/DeepSeek-V4.1-Flash-1214-GGUF](https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF) | unsloth | 603 | 1,849,656 | DeepSeek V4.1 Flash 的 GGUF 版本，来自同一作者的第三个榜单版本，量化已成为固定流程 |
| [LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) | LoyalAI | 792 | 340,642 | 三元（ternary）GGUF 6GB 对话模型，支持工具调用，激进低比特量化带来较高的实用性 |
| [jesdga/Mistral-5-Nano-Basalt](https://huggingface.co/jesdga/Mistral-5-Nano-Basalt) | jesdga | 330 | 734,675 | 基于 NemoChonk-Nano-95B-A7B-Preview 的社区量化版（basalt、mistral5、moe），是第三方最常量化的基座 |
| [meta-models/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF) | meta-models | 357 | 1,193,847 | Meta 官方自行提供的 GGUF 版本，而非仅由第三方提供，说明厂商正在主动覆盖本地部署场景 |
| [ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF) | ISTA-DASLab | 200 | 38,854 | 同一学术团队对 Muse-Glimmer 进行 GSQ-RCO 混合精度量化，规模较小但方法可复用 |

## 生态信号

**模型家族**：Qwen4-35B-A3B 是当日绝对主力（6 个条目，下载合计约 65M），Muse-Glimmer-1.5-30B（4 条）、NemoChonk（3 条）、DeepSeek-V4.1（2 条）紧随其后；30B~35B 的 A3B 稀疏 MoE 已成为社区默认的规模。**开源权重与闭源**：所有条目均提供开放权重（可下载权重）；厂商倾向采用“原生多模态 + 主动提供 GGUF/Comfy”的组合，Meta 官方发布 GGUF、Lightricks 发布单文件、Ideogram 与 black-forest-labs 发布 Comfy 版本，均属这一趋势。**量化与微调**：榜单上约一半是 GGUF 或量化版本，unsloth 一家 4 个条目、下载超过 45M；GSQ-RCO 混合精度与 NVFP4 显示低比特方案正在标准化；社区衍生方向集中在去审查（2 条）和代码蒸馏（1 条），说明实际获取仍由 GGUF 层主导。

## 值得探索

1. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — 点赞数最高（16,773）且下载 3.5M，同时覆盖图生视频、文生视频、视频转视频和多模态输入视频生成等路径，是当前最完整的开源视频生成工具组合，值得优先进行能力基准测试。
2. **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) + [unsloth GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)** — Apache-2.0 许可、35B-A3B 稀疏结构，原版与量化版合计下载量接近 4200 万，是理解“MoE 效率兼顾部署成本”最合适的模型，也可与 6 个衍生版本形成量化效果对照。
3. **[ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)** — 学术团队自研的 GSQ-RCO 混合精度量化，下载量为 6.6M，说明方法被真实选用；若关注量化研究，它的方法与 unsloth 标准 GGUF 的取舍对照价值最高。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*