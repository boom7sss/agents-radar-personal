# ArXiv AI 研究日报 2026-12-19

> 数据来源: [ArXiv](https://arxiv.org/)（AI、机器学习、视觉、影像与定量生物）| 共 50 篇论文 | 生成时间: 2026-12-19 15:29 UTC

---

# ArXiv AI 研究日报（2026-12-19）

> ⚠️ **说明**：今日检索的 50 篇投稿中**未见直接涉及超声去噪、超声重建或超声图像质量评价的论文**。为不降低质量，本报告不为凑数而编造超声成果，重点板块中改以「可迁移至超声的方法信号」呈现，并明确标注其**尚无超声验证**。补充板块则保留高质量泛 AI 进展。

---

## 1. 今日速览

- 今日投稿以**世界/动作模型（World Action Models）与视频生成物理合理性**为主轴，集中在 cs.CV，涉及决策、规划与生成一致性。
- **评估与可信度成为主线之一**：多篇论文指出通用评测指标的失效——SAE 特征描述在自然发生率下 F1 崩塌、过程奖励模型 AUROC 可被吸收标签"骗过"、CoT 与白盒监控无法发现 RL 学得的隐性偏差。
- **效率与部署**是另一密集方向：KV 前缀缓存抖动与准入控制、扩散模型缓存调度、KV 驱逐、低比特 Adam 重构，均面向真实服务/端侧场景。
- 与医学影像最接近的工作是**超声心动图基础模型 CARDIO**（C12），其"结构+运动解耦自监督"的范式对超声去噪与无参考质量评价有参考价值，但论文本身不属去噪/重建范畴。
- 若从"噪声鲁棒性"角度看，C41 的**类条件输入噪声敏感性**分析对超声散斑下的捷径特征诊断方法具有潜在借鉴意义（同样**未经超声验证**）。

---

## 2. 重点论文

### 🩺 超声去噪、重建与质量评价（含可迁移方法信号）

> 本节说明：以下 C 系列中，仅 C12 属超声相关；C13、P1、C17 为**通用方法**，其向超声 RF/IQ/通道数据迁移**尚未验证**，标注为「迁移信号」而非成果。

**C12. [CARDIO: An Echocardiography Foundation Model through Decoupled Self-supervised Learning of Cardiac Structure and Motion](http://arxiv.org/abs/2612.29373v1)**
X. Wei, S. Guo, F. A. Zaman et al. | cs.CV, cs.LG
今日唯一超声相关论文：针对超声心动图提出**解耦自监督学习**，分别建模心肌结构与运动特征，以同时保留临床有意义的结构信息和运动学表征；可作为超声无干净参考（自监督）表征学习的直接参照，但需注意其为表征学习而非去噪任务。

**C13. [Hybrid Analytic Differentiability for Physics Simulation](http://arxiv.org/abs/2612.29429v1)**（迁移信号，非超声）
E. Xing, E. Heiden, M. Macklin | cs.RO, cs.LG
指出 GPU 批处理可微仿真依赖自动微分时需"临时平滑"（ad hoc smoothing）才能获得稳定梯度，并给出解析可微替代方案；这与超声重建中**前向模型/波束形成算子**需要可靠梯度与平滑处理的问题同构，是潜在可迁移的重建框架，**尚无超声数据验证**。

**P1. [PACE: Phase-Dispersion-Aware Cache Scheduling for Accelerating Diffusion Models](http://arxiv.org/abs/2612.29356v1)**（迁移信号，非超声）
Z. Du, X. Hou, L. Zhu et al. | cs.CV
指出 Diffusion Transformer 特征缓存的调度通常由固定间隔或通用特征距离决定，二者均有偏，提出**相位色散感知**的缓存调度；对超声扩散式重建/去噪的推理加速与步数自适应有方法参考价值，但**未在超声上测试**。

**C17. [Executable annotations of SAE features](http://arxiv.org/abs/2612.29416v1)**（属 LLM/可解释性，列此因涉及"评测失真"）
A. N. Singh | cs.LG, cs.AI, cs.CL
提醒：以平衡准确率评估的 LLM 特征描述，在 $10^{-4}$ 自然发生率下 F1 跌至 0.01–0.05。这是**评测指标与真实分布不匹配**的典型警示，对超声自动质量评价中"不平衡退化类型"的指标设计同样重要，但本身非超声工作。

---

### 🧠 大语言模型（架构、训练、对齐、评估）

**L11. [Joint Discrete Diffusion](http://arxiv.org/abs/2612.29437v1)**
A. Bjerregaard, O. Winther | cs.LG, cs.AI, cs.CL
离散扩散语言模型可并行生成，但步内各 token 独立采样导致低步数时质量骤降；本文提出 **JoDD** 对联合 token 分布建模，是并行解码质量与步数权衡上的架构性改进。

**L25. [CRISP: Validity Criteria for Intervention-Based Chain-of-Thought Faithfulness](http://arxiv.org/abs/2612.29399v1)**
S. Tayebi Arasteh, A. Maier, D. Truhn | cs.CL, cs.AI, cs.LG
给出干预式 CoT 忠实性度量的**有效性前提**：仅当 teacher-forced 复现在自由生成下能再现原答案时，答案变化才可解释——为当前大量"注入修改链"实验补上了严谨性判据。

**L39. [In-Context Learning as a Rehearsal of Recovery for Depth Pruning](http://arxiv.org/abs/2612.29360v1)**
G. Kim, S. Yun | cs.LG, cs.CL
指出既有深度剪枝准则只能衡量"移除前的损伤"，无法判断"修复后能否恢复"；作者将 ICL 视为恢复能力的演练，为**剪枝后可修复性**提供新的选择依据。

**L50. [ReAdam: Reformulating Adam for Low-bit Quantization](http://arxiv.org/abs/2612.29311v1)**
D. Prabhu, D. Jurafsky, P. Jyothi | cs.LG, cs.AI
针对 Adam 一/二阶动量带来的显存开销，重构 Adam 以适配低比特量化，属训练侧显存效率改进，对端侧/大模型部署有直接价值。

---

### 🤖 智能体与推理（规划、工具使用、多智能体、思维链）

**A14. [FrontierCutBench: Benchmarking AI Agents for Professional Video Editing and Creation](http://arxiv.org/abs/2612.29424v1)**
Q. Liu, C. Liu, W. Li et al. | cs.AI
构建端到端视频制作基准，要求智能体完成"理解原始多模态素材→规划剪辑→调用代码/编辑工具→渲染成片"全闭环；相比现有只测视觉子任务或短片段扩散编辑的基准，更贴近真实工具链使用。

**A26. [Teaming Without Capitulation: Measuring How Human-AI Teams Co-Adapt](http://arxiv.org/abs/2612.29398v1)**
M. Gombolay | cs.AI, cs.HC, cs.LG
基于 106 项实验的元分析指出：人机团队平均优于人类单独（g = 0.64），却**劣于人机中更优的一方**（g = -0.23）；论文关注团队协同适应而非单纯性能增益，为"协同机制的测量"提出框架。

**A34. [Self-Induced Livelock in LLM Agent Harnesses](http://arxiv.org/abs/2612.29384v1)**
X. Xu, Y. Liu, Y. Liu et al. | cs.SE, cs.AI
揭示 agent harness 的**上下文压缩**可能丢弃模型需要的文件，重读触发再次压缩，形成自诱导活锁（livelock）；属真实工程可靠性缺陷，对长时任务系统设计有直接警示。

**A47. [Negotiation-Based Attacks on Language Model Agents](http://arxiv.org/abs/2612.29325v1)**
A. Hans, O. Suciu, K. Fawaz et al. | cs.CR, cs.AI, cs.CL
指出 agent 之间多轮协商中"是否可共享某条用户信息"依赖任务上下文，因此无法简单以拒答防御；提出**协商式攻击**设定，为 agent-to-agent 安全建立新威胁模型。

**A43. [To Fool a Judge, Fool Yourself: CoT and White-Box Monitors Can Miss Biases Learned via RL with LLM Judges](http://arxiv.org/abs/2612.29341v1)**
A. Karvonen, J. Treutlein, J. Betley et al. | cs.LG, cs.AI
研究用 LLM judge 做奖励的 RL 可能训出隐性偏差，并检验 CoT 监控与白盒可解释性方法能否发现；结论警示**现有监控手段存在盲区**，对 RLHF 管线可靠性评估重要。

---

### 🔧 方法与框架（新技术、基准测试、效率优化）

**M18. [DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models](http://arxiv.org/abs/2612.29415v1)**
J. Choi, S. Kim, B. Roh et al. | cs.CL, cs.LG, cs.SD
全双工语音对话中**双方每一音频帧都写入 KV 缓存**，沉默时内存也会随会话时长增长；论文先分析缓存内容再学习驱逐策略，直击实时语音系统内存瓶颈。

**M31. [Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving](http://arxiv.org/abs/2612.29390v1)**
A. Valse, M. Samani, A. Jannesari | cs.LG, cs.DC, cs.PF
在 SGLang/vLLM 的 FCFS 调度下，超过引擎"全 miss 吞吐"后稳态服务依赖高 KV 命中率，一次短时负载突增即可引发**前缀缓存抖动**；给出稳定性边界与准入控制，属 agent 服务化的实际容量问题。

**M27. [EVidRL: Efficient Long-Video Reinforcement Learning through Cross-Stage Execution Orchestration](http://arxiv.org/abs/2612.29397v1)**
F. Yan, A. Wang, H. Dai et al. | cs.LG, cs.CV
针对 GRPO 类算法在长视频上生成/优化共享前缀的多轨迹导致的高开销，提出**跨阶段执行编排**以提升长视频 RL 效率，服务于视频理解 VLM。

**M49. [Posterior Sampling in Gaussian Mixture Models Beyond the Clusterability Threshold](http://arxiv.org/abs/2612.29319v1)**
S. Kumar, P. Sarkar, K. Tian et al. | stat.ML, cs.DS, cs.LG
研究高斯混合模型在**可聚类阈值之外**的后验采样，指出 GMM 在估计与后验采样之间存在强烈反差；属带理论保证的统计方法推进，对不确定性量化有基础价值。

---

### 📊 应用（垂直领域、多模态、代码生成）

**C10. [MEO-WM: Multi-view Efficiency-Oriented World Model for Better Zero-Shot Robotic Planning](http://arxiv.org/abs/2612.29441v1)**
Y. Lyu, S. Ambrogio, Z. Li et al. | cs.CV, cs.RO
现存零样本机器人规划的潜空间世界模型多依赖**单一相机视角**，限制三维感知精度与遮挡鲁棒性；本文以多视角、面向效率的世界模型改进零样本操作规划。

**C42. [SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation](http://arxiv.org/abs/2612.29342v1)**
H. Chen, G. Lv, K. Zhang et al. | cs.RO, cs.AI
指出近期 WAM 依赖数十亿参数的预训练视频/VLM 骨干导致推理延迟过高，提出**从零训练的滚动多时域潜空间世界-动作模型**，面向实时机器人操作。

**C45. [CloudWeaver: Generative 3D Cloud Reconstruction from a Single Satellite Image](http://arxiv.org/abs/2612.29328v1)**
P. Borne Pons, K. D. Lamb, M. Czerkawski et al. | cs.CV, cs.LG
从单张卫星顶视影像生成三维云结构，以弥补被动成像缺三维、雷达/激光仅得一维垂直幕的观测缺口；是**观测受限条件下的生成式三维重建**（与超声三维重建问题结构相似，但领域不同）。

**A44. [Across Six Countries, Many People Feel Understood by AI, Even Though It Misjudges Their Moral Values](http://arxiv.org/abs/2612.29329v1)**
D. Dillion, B. A. Helgason, B. Wang et al. | cs.CL
对埃及、印度、哈萨克斯坦、墨西哥、尼日利亚、美国共 586 名聊天机器人用户调查：39%–79% 曾寻求个人建议，用户"被理解感"与模型对其道德信念的预测准确度**并不同步**；是少见的跨国人类-AI 认知实证。

---

## 3. 研究趋势信号

今日投稿出现三个清晰信号：其一，**世界-动作模型（WAM）正从"堆参数"转向"高效与可控"**（MEO-WM、SwiftWAM、AMoMo、WAMology），并在自动驾驶安全场景（DangerWorld）扩展；其二，**评测方法论反叛**成为主线——SAE 描述在自然发生率下失效、过程奖励 AUROC 被吸收标签放大、干预式 CoT 忠实性缺少有效性前提，多篇论文在提示"漂亮指标不可信"；其三，**服务化与端侧效率**密度上升，涵盖前缀缓存抖动准入控制、全双工语音 KV 驱逐、特征缓存调度与低比特优化器。超声方向今日投稿缺失，跨模态"噪声/扰动诊断"与"解耦自监督"是相对最接近的可迁移线索。

---

## 4. 值得精读

1. **[CARDIO: An Echocardiography Foundation Model through Decoupled Self-supervised Learning of Cardiac Structure and Motion](http://arxiv.org/abs/2612.29373v1)**
今日唯一超声相关论文。其"结构与运动解耦 + 自监督"的路线，恰好对应超声无干净参考条件下同时保留解剖边界（结构保真）与心肌运动信息的核心难处，值得作为超声表征学习与下游质量评价的基线方法论精读。

2. **[Executable annotations of SAE features](http://arxiv.org/abs/2612.29416v1)**
虽属 LLM 可解释性，但给出的教训具有普适性：**在自然低发生率下重算指标，很多"看似有效"的描述会崩塌**。若你将做无参考超声质量评价或异常/伪影检测，这篇是设计评测协议前必须读的警示文。

3. **[Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving](http://arxiv.org/abs/2612.29390v1)**（或可按需替换为 [DuplexKV](http://arxiv.org/abs/2612.29415v1)）
若你的关注点包含**端侧/实时部署**，这两篇提供了从"模型压缩"转向"系统级内存与缓存动力学"的完整实证视角：前者给出吞吐阈值与准入控制的稳定性边界，后者处理全双工语音下缓存随时长膨胀的具体机制。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*