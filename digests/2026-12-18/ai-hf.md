# Hugging Face 热门模型日报 2026-12-18

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-18 16:17 UTC

---

# Hugging Face 热门模型日报（2026-12-18）

## 今日速览

本期榜单由 **Qwen4-35B-A3B** 主导（点赞 10,483、下载 403,520）；其 GGUF 量化版本合计下载已超过 5,000 万次，成为本周最集中的生态现象。**Lightricks/LTX-2.5** 以 16,158 个点赞成为点赞最高的视频模型，说明视频生成正在从实验性需求转向实际生产场景。**DeepSeek-V4.1-Flash-1214** 稳居语言模型主线，围绕它的量化与去审查版本同期上榜。此外，围绕 Qwen4 的社区微调与混合精度量化（GSQ-RCO）活动明显增多，Molde 与多元模态模型同时起步，多模态和视频模型的热度与下载转化都很突出。

---

## 热门模型

### 🧠 语言模型（LLM、对话、指令微调）

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 10,483 | 403,520 |

- 本周最具人气的模型，采用 `qwen4_moe` 混合专家架构；该模型采用 Apache-2.0 许可，并同时参与图像-文本任务。它也是本周量化与社区微调生态的“母模型”，点赞与下载双高，热度效应最明显。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 3,722 | 90,338 |

- DeepSeek V4.1 的 Flash 版本，代号 1214，采用 `deepseek_v41` 架构并支持图像-文本输入。它是本周第二个被大量派生量化与社区改写的基座。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [Nanbeige/Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B) | Nanbeige | 1,681 | 19,732 |

- 3B 小规模纯文本生成模型，属于 Nanbeige 4.3 版本线；在端侧或轻量化场景中，它是少数仍有一定关注度的纯文本模型。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [BILGEM-AI/Bilge-9B-base](https://huggingface.co/BILGEM-AI/Bilge-9B-base) | BILGEM-AI | 634 | 8,122 |

- 基于 Qwen3 的 9B 基座模型，由土耳其 BİLGEM 发布，代表本周区域性机构自研基础模型的动向。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [thinkingmachines/Inkling-2-Mini-Base](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base) | thinkingmachines | 533 | 10,130 |

- Inkling 2 系列的 Mini 基座模型，采用 `inkling2_loop` 架构并基于 MoE，是本周架构层面较有新意的开源尝试。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [Cloudflare/clef-2](https://huggingface.co/Cloudflare/clef-2) | Cloudflare | 496 | 3,886 |

- Cloudflare 的 clef~2~ 模型，基于 `qwen4_moe` 进行改造；它因基础设施厂商入局开源模型而受到关注。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [mistralai/NemoChonk-Flash-422B-A24B-Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview) | mistralai | 469 | 1,840 |

- 422B 总参数、24B 激活的预览版大 MoE，采用 vLLM 部署并支持英、法、德三语；体量最大，但处于预览阶段，因此传播度有限。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | mistralai | 1,299 | 6,081 |

- 同系列 Nano 版本，95B 总参数、7B 激活，支持多语言对话；以更低推理成本换来本周更高人气。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) | LoyalAI | 462 | 147,378 |

-  Ternary（三元权重）GGUF 模型，主打 6GB 显存可运行，并具备工具调用能力；下载与点赞的比值偏高，说明它确实被部署使用。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored](https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored) | OpenUncensored | 578 | 6,131 |

- DeepSeek V4.1 Flash 的去审查社区版本，采用 safetensors 格式原生发布。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF](https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF) | banyohavlusu23 | 437 | 378,110 |

- 基于 Qwen4-35B-A3B、以 Fable-5 编码能力做蒸馏的 GGUF 版本；下载量远超点赞，是典型的“实用优先”型发布。

### 🎨 多模态与生成（图像、视频、音频、文本到X）

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 16,158 | 3,367,235 |

- 本周点赞最高模型。单文件 diffusion 视频模型，覆盖图生视频、文生视频、视频转视频与图像-文本转视频；高点赞与超过 336 万次的下载共同表明，视频生成已进入高频使用阶段。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) | baidu | 3,472 | 52,133 |

- 百度的 SVG 生成/特征抽取模型，基于 `deepseek_vl_v2`；它以矢量图形生成这一较冷门的方向获得本周第三高点赞。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) | ideogram-ai | 1,350 | 9,515 |

- Ideogram 4.6 开发版，使用 diffusers 格式，支持图像编辑与文生图；它是该系列正式发布通道。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) | ideogram-ai | 1,261 | 451,787 |

- 同一模型面向 ComfyUI 的单文件打包版本；它的下载量约为 diffusers 版的 47 倍，强有力地说明用户路径正在向 ComfyUI 集中。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 1,100 | 9,944 |

- 音乐与歌曲生成的文本到音频模型，是本周榜单中唯一的音乐生成模型。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [fishaudio/realtime1-mini-thinker](https://huggingface.co/fishaudio/realtime1-mini-thinker) | fishaudio | 340 | 1,647 |

- fish_omni 架构的实时语音智能体模型，面向语音 agent 场景，采用低延迟定位。

### 🔧 专用模型（代码、机器人、3D、决策）

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B) | SteelmanLabs | 615 | 4,101 |

- 该 0.8B 模型面向计算机使用、浏览器使用、GUI agent 与 VLA（视觉-语言-动作），标签为 robotics，是本周机器人/GUI 智能体方向的代表。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [apple/FLiTo](https://huggingface.co/apple/FLiTo) | apple | 341 | 0 |

- Apple 的图像到 3D 模型，使用高斯泼溅（gaussian-splatting）并基于 MLX 实现；下载数仍为 0，但点赞已经起量，属于刚发布、设计审慎的潜伏型项目。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [Sandflow/dust-research-v1-9b](https://huggingface.co/Sandflow/dust-research-v1-9b) | Sandflow | 299 | 2,291 |

- 基于 `qwen3_5` 的 9B 研究型模型，标签同时带有图像到 3D 能力，定位偏研究。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4) | nvidia | 271 | 2,800 |

- Nemotron 3.5 的决策向 8B 模型，直接以 NVFP4 精度发布，并与 vLLM 配套；这是厂商原生低精度发布的样例。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [ego-ai/Gemma-4-31B-Persona-Voice-GGUF](https://huggingface.co/ego-ai/Gemma-4-31B-Persona-Voice-GGUF) | ego-ai | 362 | 221,095 |

- Gemma-4-31B 的人设语音 GGUF 版本，标签中包含 speech-to-speech，下载量达到 22 万。

### 📦 微调与量化（社区微调、GGUF）

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,264 | 36,286,946 |

- 本周下载冠军，下载量为 3,629 万次。unsloth 的 Qwen4 官方量化包已成为社区默认入口，流量集中度极高。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 4,203 | 14,535,156 |

- 去审查版 Qwen4 GGUF，下载量为 1,454 万次；点赞数略低于 unsloth 版，但同样有海量部署。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 1,507 | 8,330,856 |

- “abliterated + UD” 路线的去审查量化版，833 万次下载显示该类改写仍有稳定需求。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,454 | 5,775,642 |

- 来自 DASLab 的 GSQ-RCO 混合精度量化，577 万次下载；这是本周技术含量最高的量化路线之一。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [unsloth/DeepSeek-V4.1-Flash-1214-GGUF](https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF) | unsloth | 404 | 1,274,213 |

- DeepSeek V4.1 Flash 的 unsloth 量化版，下载量已达 127 万次，说明 Qwen4 之外的量化需求也在同步扩张。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF](https://huggingface.co/AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF) | AtomicChat | 494 | 357,581 |

- AtomicChat 将“去审查 + GSQ-RCO 量化”两套改法叠加在同一基座上，属于本周典型的复合派生路径。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [ukisai/Swift-Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B-GSQ-RCO-GGUF) | ukisai | 356 | 422,351 |

- ukisai 的 Swift 系 GSQ-RCO 量化版，下载量为 42 万次。

| 模型 | 作者 | 点赞 | 下载 |
|---|---|---|---|
| [ukisai/Swift-Qwen4-35B-A3B](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B) | ukisai | 678 | 6,181 |

- Swift 系列的 safetensors 微调版本（非量化），是上周量化版的上游来源。

---

## 生态信号

本周 Qwen4-35B-A3B 是生态绝对中心：它自己的点赞突破 1 万、下载突破 40 万；其衍生版本（unsloth 官方量化、AtomicChat 去审查、SC117 abliterated、ISTA-DASLab 与 ukisai 的 GSQ-RCO）合计下载量已超过 5,000 万次；这些下载量远高于其点赞数，说明榜单热度中相当一部分来自实际部署，而不仅是“围观”。以 MoE 架构为主、Qwen 血统最为集中，DeepSeek V4.1 Flash 形成第二条量化与改写链。低精度路线明显分化：一类以 NVFP4 为代表，由厂商原生发布；另一类是 GSQ-RCO 社区混合精度。三元权重（loyal-6gb）与 NVFP4 反映出推理成本正在成为研发的首要压力来源。多模态方面，视频（LTX-2.5）与图像编辑（Ideogram 的 ComfyUI 版下载量远超 diffusers 版）主导用户路径；音频（ACE-Music、fishaudio 实时语音）与 3D（FLiTo、dust-research）已进入榜单，但绝对体量仍有限。多语言和多地区模型（Bilge-9B、NemoChonk 的 en/fr/de）仍在稳步出现，开源权重依旧是主流供给，但大参数模型前缀多带 “Preview”，说明厂商仍保留正式发布节奏。值得注意的是，去审查版占据的下载份额并未随监管话题收敛，反而通过叠加 GSQ-RCO 等量化方案持续扩张。

---

## 值得探索

1. **[ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)**（2,454 赞 / 577 万下载）
   作为本周信息密度最高的量化方案，它结合 GSQ 与 RCO 混合精度，值得纳入精度恢复实验的基准组，与 unsloth 的常规 GGUF 做同条件对照。

2. **[SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF)**（1,507 赞 / 833 万下载）
   下载量远超点赞，是本周最值得研究的“用户真实选择”：它说明该类改写已稳定落地。适合作为评估后训练对齐代价的样本。

3. **[apple/FLiTo](https://huggingface.co/apple/FLiTo)**（341 赞 / 0 下载）
   下载量仍为 0 但点赞已经起量，且使用 MLX 原生实现带来苹果生态的运行时价值；作为图像到 3D 的新路线（高斯泼溅），它具备早期介入的窗口。

补充一个值得跟踪的信号：**[ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy)** 与 diffusers 版的下载量相差约 47 倍，是判断图像生成社区在实际工作流的分布的最直观指标。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*