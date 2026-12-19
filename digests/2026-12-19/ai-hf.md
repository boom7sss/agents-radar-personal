# Hugging Face 热门模型日报 2026-12-19

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-19 15:29 UTC

---

# Hugging Face 热门模型日报（2026-12-19）

## 今日速览

今日榜单由**视频生成**和**Qwen4 生态**两项主导：Lightricks 的 LTX-2.5 以 16,284 个赞排名第一，Qwen4-35B-A3B 官方权重以 10,674 个赞紧随其后，其第三方量化版本下载量分别达到 3,763 万和 1,523 万。DeepSeek-V4.1-Flash-1214 及其 GGUF、去审查变体构成另一条主线，显示出“官方首发 → 社区量化/去审查”的扩散链条。值得留意的是，**GGUF 量化几乎成为大型模型的标配第二形态**，unsloth、AtomicChat、ISTA-DASLab 等发布方占据近三分之一席位。此外，Ideogram-4.6、ACE-Music 与 fishaudio 实时语音模型说明图像编辑、音乐生成和实时语音已形成独立的活跃用户群体。苹果的 FLiTo（image-to-3d）在下载量为 0 的情况下仍获得 490 个赞，反映社区对实验性 3D 研究的高度先行关注。

---

## 热门模型

### 🧠 语言模型（LLM、对话模型、指令微调）

| 模型 | 作者 | 点赞 | 下载 | 说明 |
|---|---|---|---|---|
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 10,674 | 423,983 | Qwen4 系列的 MoE（35B 总参数 / 3B 激活）旗舰，官方发布，Apache-2.0 协议；今日全榜点赞第二高的模型，也是众多衍生量化版本的基座。 |
| [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 3,971 | 110,420 | DeepSeek V4.1 的 Flash（轻量）版本，支持图文输入，是本周最受关注的官方新版本之一。 |
| [mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | mistralai | 1,630 | 15,516 | Mistral 的 NemoChonk 系列 95B 总参数 / 7B 激活预览版，原生支持 vLLM 与英法双语，是 Mistral 进军超大稀疏 MoE 的信号。 |
| [mistralai/NemoChonk-Flash-422B-A24B-Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview) | mistralai | 597 | 4,434 | NemoChonk 家族 422B 总参数 / 24B 激活的更大规模 Flash 预览版，与 Nano 一同发布，展示 Mistral 的超大 MoE 路线。 |
| [meta-models/Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | meta-models | 601 | 4,645 | Muse-Glimmer 1.5 的 30B 对话模型，由 Meta 模型账号发布，是榜单上少数由 Meta 主导的通用模型。 |
| [thinkingmachines/Inkling-2-Mini-Base](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base) | thinkingmachines | 561 | 11,699 | Thinking Machines 的 Inkling-2 Mini 基座，采用 inkling2_loop 架构与 MoE，是该机构循环架构路线的第二次迭代。 |
| [Cloudflare/clef-2](https://huggingface.co/Cloudflare/clef-2) | Cloudflare | 542 | 4,414 | Cloudflare 发布的 clef-2，标签指向 qwen4_moe；云厂商自研或微调的稀疏模型进入榜单，值得关注其边缘部署用途。 |
| [ukisai/Swift-Qwen4-35B-A3B](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B) | ukisai | 728 | 6,903 | Qwen4-35B-A3B 的社区 Swift 变体，权重与模板齐备，是基座发布后的早期微调代表。 |
| [LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) | LoyalAI | 527 | 219,511 | 6GB 体积的三元（ternary）GGUF 对话模型，具备工具调用能力，主打极低内存占用，适合在低配设备上运行。 |
| [nvidia/Nemotron-Labs-Cascade-3-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) | nvidia | 185 | 1,392 | NVIDIA Nemotron Cascade 3，30B 总参数 / 3B 激活的 nemotron_h 架构文本生成模型，代表 NVIDIA 的稀疏化研究线。 |

### 🎨 多模态与生成（图像、视频、音频、文本到X）

| 模型 | 作者 | 点赞 | 下载 | 说明 |
|---|---|---|---|---|
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 16,284 | 3,407,951 | 单一文件的扩散模型，同时支持图生视频、文生视频和视频生视频；今日点赞第一，并且拥有超过 340 万的实际下载量，是榜单中“既热门又实用”的代表。 |
| [ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) | ideogram-ai | 1,378 | 10,028 | Ideogram 4.6 的开发版图像编辑模型，采用 diffusers 与 safetensors 格式，是官方标准形态。 |
| [ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) | ideogram-ai | 1,343 | 468,535 | 同上模型的 ComfyUI 单文件打包版，下载量是标准版的 46 倍，直接说明 ComfyUI 已成为图像编辑的主要分发渠道。 |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 1,182 | 10,868 | 文本到音频的音乐与歌曲生成模型，V1 的 Flash 版本，是唯一位居此位的音乐生成模型。 |
| [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) | baidu | 3,509 | 54,865 | 百度发布的 SVG 生成/特征抽取模型，基于 deepseek_vl_v2 架构，定位矢量图形生成这一相对空白的场景。 |
| [apple/FLiTo](https://huggingface.co/apple/FLiTo) | apple | 490 | 0 | 苹果的 image-to-3d 模型，采用 gaussian-splatting 路线并支持 MLX，是榜单中唯一下载量为 0 的模型，说明研究界对其“提前关注”的典型情况。 |
| [fishaudio/realtime1-mini-thinker](https://huggingface.co/fishaudio/realtime1-mini-thinker) | fishaudio | 384 | 1,856 | Fish Audio 的实时语音-文本到文本模型，面向 voice-agent 场景，fish_omni 架构，反映实时语音交互的细分需求。 |
| [Sandflow/dust-research-v1-9b](https://huggingface.co/Sandflow/dust-research-v1-9b) | Sandflow | 334 | 3,266 | 沙箱研究型 9B 多模态模型，基于 qwen3_5，同时带有 image-to-3d 标签，属于实验性多模态研究。 |
| [naklecha/caramel-2](https://huggingface.co/naklecha/caramel-2) | naklecha | 288 | 4,601 | 文本转语音模型，MLX 格式，是 Apple Silicon 本地语音合成的轻量方案。 |

### 🔧 专用模型（代码、数学、医疗、嵌入）

| 模型 | 作者 | 点赞 | 下载 | 说明 |
|---|---|---|---|---|
| [SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B) | SteelmanLabs | 642 | 4,604 | 0.8B 的机器人与 GUI/浏览器智能体模型（vla），超小体量面向 computer-use 与 browser-use 任务，是智能体方向的低门槛选项。 |
| [nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4) | nvidia | 332 | 3,304 | 面向决策任务的 8B 模型，NVFP4 低精度权重并原生适配 vLLM，是 NVIDIA 硬件-模型协同优化的产物。 |
| [banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF](https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF) | banyohavlusu23 | 495 | 468,812 | 基于 Qwen4-35B-A3B 用 Fable-5 蒸馏出的编码专用 GGUF，下载量远超点赞，说明存在实际使用需求。 |

### 📦 微调与量化（社区微调、GGUF、AWQ）

| 模型 | 作者 | 点赞 | 下载 | 说明 |
|---|---|---|---|---|
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,371 | 37,639,329 | 全榜下载量第一（3,763 万），unsloth 出品的 Qwen4 官方 GGUF 量化，是 Qwen4 生态事实上的本地部署入口。 |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 4,327 | 15,230,957 | Qwen4-35B-A3B 的去审查 GGUF（兼容 llama.cpp），下载量 1,523 万，与 unsloth 版形成两极。 |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,504 | 6,040,017 | ISTA 实验室的 GSQ-RCO 混合精度量化研究版权重，把量化算法研究直接打包为可下载模型，学术量化路线少见的高热度。 |
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 1,571 | 8,787,759 | abliterated + UD 量化组合件，878 万下载，显示“去对齐 + 高质量量化”已成稳定社区需求。 |
| [OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored](https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored) | OpenUncensored | 632 | 6,925 | DeepSeek-V4.1-Flash 的去审查全精度版本，保留 transformers/safetensors 格式。 |
| [AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF](https://huggingface.co/AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF) | AtomicChat | 558 | 446,872 | 上述去审查版的 GSQ 量化 GGUF，44 万下载，说明去审查权重与量化服务的组合在发布数天内就能获得热度。 |
| [unsloth/DeepSeek-V4.1-Flash-1214-GGUF](https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF) | unsloth | 459 | 1,469,690 | DeepSeek 官方 Flash 版的 unsloth GGUF 量化，147 万下载，是同一基座最常见的本地部署形态。 |
| [unsloth/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) | unsloth | 241 | 134,024 | Muse-Glimmer 1.5 的 GGUF 量化，13 万下载，延续 unsloth 对几乎所有新基座的“当日跟进”策略。 |

---

## 生态信号

今日榜单的信号非常集中：**Qwen4-35B-A3B 是绝对的生态枢纽**，官方模型、unsloth 标准量化、去审查版、混合精度量化研究和编码蒸馏版这五条支线同榜，下载量合计超过 7,000 万次，仅官方模型和社区量化版本就提供了事实上的“一基座多形态”市场。DeepSeek-V4.1-Flash 紧随其后，复制了“官方发布 → GGUF → 去审查”的扩散链。开源权重占据榜单绝大多数席位，闭源厂商的新发布几乎不出现；但云厂商和平台方（Cloudflare、百度、NVIDIA、苹果）正加速将自有模型放到开放权重生态中获取关注。量化活动是本周最鲜明的现象：GGUF 不再只是配套，而是按“GSQ-RCO 混合精度、abliterated、UD、三元压缩”等迭代路线展开，量化算法研究团队（ISTA-DASLab）与量化服务方（unsloth）开始直接竞争注意力。另外，ComfyUI 单文件版的下载量远超官方 diffusers 版本（Ideogram-4.6 差距 46 倍），提示图像生成的分发渠道正在向工作流工具集中。

---

## 值得探索

1. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — 唯一同时支持图生视频、文生视频和视频生视频的单一文件扩散模型，点赞 16,284 与下载 340 万双重领先，是本周投入产出比最高的尝试对象；单文件形式也意味着集成成本低。

2. **[ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)** — 少见地把混合精度量化研究直接以可运行权重发布，并与 unsloth 的标准 GGUF 在同基座上可直接对比，适合量化方法研究者参考。

3. **[apple/FLiTo](https://huggingface.co/apple/FLiTo)** — image-to-3d + gaussian-splatting + MLX 的组合，490 赞、0 下载说明它是研究先行型发布，对关注 3D 生成与 Apple 生态本地推理的读者具有明确跟踪价值。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*