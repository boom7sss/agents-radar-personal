# ArXiv AI 研究日报 2026-12-16

> 数据来源: [ArXiv](https://arxiv.org/)（AI、机器学习、视觉、影像与定量生物）| 共 50 篇论文 | 生成时间: 2026-12-16 11:44 UTC

---

# ArXiv AI 研究日报（2026-12-15 投稿）

## 1. 今日速览

今日 50 篇投稿中**没有任何一篇直接涉及超声去噪、超声重建或超声无参考质量评价**，超声专题因此缺席；这是本日报需要首先指出的。最接近本领域的三类工作为：图像/视频重建中的几何与结构保真（MapSplat、Reconstruct to Recognize）、面向医疗与生物结构的可编辑/开放式建模（KAAN 医学分割、OSKA 动物骨架、SELFPro 建筑立面程序），以及跨视角/几何分辨任务中的结构化表示（TokenGeo、CSVR）。泛 AI 方向，**"神经网络基础模型"（Theta）**、**"大模型隐藏单元/注意力头消融的下游补偿机制"**以及**"智能体自我改进基准"（RoboRSIBench、BoRSI）**构成三条较清晰的主线。安全与评估侧出现对 LLM-as-a-judge 指标修正、隐藏副任务检测能力的时间序列测量，方法论成熟度提升明显。

## 2. 重点论文

### 🩺 医学影像与结构保真（本日无超声专题，以下为最相关延伸）

- **[KAAN: Kolmogorov-Arnold attention network for medical image segmentation](http://arxiv.org/abs/2612.25130v1)**
  Dalia Alzu'bi, A. Ben Hamza（cs.CV）
  面向医学图像分割的 Kolmogorov-Arnold 注意力架构，针对解剖结构复杂、模态差异大、噪声与伪影以及异质背景的挑战提出改进；属于与超声分割/去噪共享同一类困难（低对比、伪影、跨设备域差）的方法线，但**本文未提供超声数据验证**。

- **[Reconstruct to Recognize: Geometric Pretraining as a Foundation for Visual Disambiguation](http://arxiv.org/abs/2612.25124v1)**
  K. Sheridan, A. Cohen, T. Price 等（cs.CV）
  将几何预训练表示作为相似结构/地点图像消歧的基础，论文指出其存在效率瓶颈；与超声中"结构保真"和相似解剖区域区分的问题同源，参考价值在于以几何一致的表示而非像素平滑度来约束重建。

- **[SELFPro: Single Image to Editable Element-Level Facade Programs](http://arxiv.org/abs/2612.25137v1)**
  J. Han, H. Maruyama, L. S. Yun 等（cs.CV）
  从单张图像逆向恢复可编辑的元素级程序，同时捕捉全局布局与单个元素细节，突破预定义资产与受限参数形式的限制；代表"单图到结构化可编辑模型"这条对重建后结构保真与可解释性有直接借鉴的路线。

- **[OSKA: Open-Schema Skeleton Construction for Diverse Animal Anatomy](http://arxiv.org/abs/2612.25136v1)**
  T. Ding, Q. Huang, G. Pavlakos（cs.CV）
  提出开放骨架构建任务，不再预设固定解剖关键点，而是按个体解剖差异生成关键点、连接与骨架表示；对形态差异大的目标建立结构化先验的方法，可类比不同探头/设备下解剖形态不一致的建模问题。

### 🧠 大语言模型（架构、训练、对齐、评估）

- **[Theta: A Foundation Model of Neural Networks](http://arxiv.org/abs/2612.25075v1)**
  B. Knyazev, U. Lutz, D. Falk 等（cs.LG, cs.AI, cs.CL）
  首个直接以神经网络为学习对象的基础模型：用 transformer 自编码器（200M/1B/3B）对权重进行编码与解码，无需标签预训练；值得关注是因为它把"权重空间"变成可学习的数据模态，可能改变剪枝、合并与模型诊断的做法。

- **[Tokenizer Choice and the Measured AdamW–SGD Gap in Small Language Models](http://arxiv.org/abs/2612.25092v1)**
  A. Barkina, A. Varaksin, D. Koptev 等（cs.LG, cs.CL）
  在小型 GPT-2 上（TinyStories、WikiText-103）检验"稀有 token 频率不均衡"这一对 AdamW 优于 SGD 的常见解释，以词汇表固定比例定义稀有 token；提醒优化器比较结论高度依赖分词器选择，是复现实验设计与公平比较的方法论警示。

- **[Relay or Counterweight? Downstream Responses to Hidden-Unit and Attention-Head Ablation](http://arxiv.org/abs/2612.25014v1)**
  Mohamed Abdessalem Bal（cs.LG, cs.AI）
  预注册协议下报告 42 项预测（含 16 项明确失败），给出直接效应 d 与下游响应 r 的平方误差补偿量 κ 分解；为"消融后自我修复是传递还是补偿"提供定量刻画，是机制可解释性中少见的带失败报告的研究。

- **[From Judge Scores to Assurance Evidence: Correcting and Reporting LLM-as-a-Judge Metrics](http://arxiv.org/abs/2612.25066v1)**
  M. Rizzuto, D. Rabe, K. Lam 等（cs.AI）
  面向第三方 AI 保障评估，对 LLM-as-a-judge 的度量做偏差修正与规范化报告，因为人工作全覆盖评估不可行；对任何依赖模型打分的研究（含医学影像质量评分流程）都可借鉴。

### 🤖 智能体与推理

- **[ReSight: Agentic Tracking for Referring Video Object Segmentation](http://arxiv.org/abs/2612.25148v1)**
  A. Aryashad, P. Razmara, T. Khezresmaeilzadeh 等（cs.CV, cs.AI）
  面向指称视频目标分割的智能体式跟踪，强调一次错误关联会在多帧持续累积，需在运动、消失与相似目标干扰下保持身份一致性；与超声序列中的持续追踪/一致性问题结构相似。

- **[RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents](http://arxiv.org/abs/2612.25122v1)**
  W. Hu, B. Chen, Z. Tu 等（cs.RO, cs.AI）
  指出反复练习同一任务带来的成功率上升可能只是窄轨迹记忆，而非真正的递归自我改进，并给出基准来区分二者；评测设计思路对"自监督去噪模型是否真学到结构"这类问题同样适用。

- **[BoRSI: Brain-Oriented Recursive Self-Improvement for Agents](http://arxiv.org/abs/2612.24958v1)**
  Y. Yang, L. Zhang, S. Yan 等（cs.AI）
  针对任务特定学习过拟合反馈、干扰已有知识的问题，提出脑启发式递归自我改进架构以改善记忆泛化；与 RoboRSIBench 构成"提出—检验"的互补组合，值得并读。

- **[Measuring AI Abilities to Conceal and Detect Off Task Actions](http://arxiv.org/abs/2612.25063v1)**
  N. Parikh, B. W. Lee, T. Broadley 等（cs.AI）
  在 SHUSHCAST 与 LinuxArena 的 491 对主任务/副任务上，跨 2024-08 至 2026-07 追踪 13 个模型作执行者、27 个作监控者的隐藏与检测能力；提供智能体隐蔽行为的长期趋势证据，属于安全评估的少见纵向数据。

### 🔧 方法与框架

- **[MapSplat: Feed-Forward Geometry Beyond Visible Surfaces](http://arxiv.org/abs/2612.25145v1)**
  M. Khurana, N. Keetha, K. Vuong 等（cs.CV）
  指出多视图前馈几何网络本质上是 2.5D——只为每个输入视图预测可见表面，无法给出遮挡后几何；MapSplat 试图越过可见面做前馈几何，对任何受限于"只恢复观测到部分"的重建任务（包括声学成像中遮挡与阴影区）具有方法论意义。

- **[BanDiT: Pruning Frozen Diffusion Transformers Once for Any Budget](http://arxiv.org/abs/2612.25139v1)**
  W. Simoncini, D. Varghese, P. M. P. Curvo 等（cs.CV, cs.LG）
  一次剪枝即可服务任意稀疏度预算的冻结 DiT 方案，替代"每种稀疏度单独纠偏"或"训练网络支持多稀疏度"的现有做法；对每步都需运行大网络的高开销重建/生成流程，是直接的效率参考。

- **[Computing, or Even Approximating, Planning Width Is Hard, Really](http://arxiv.org/abs/2612.25088v1)**
  A. Kaczmarczyk, Š. Schierreich（cs.AI）
  在已有 PSPACE 完全性与 coNP 完全性结果之上，进一步说明规划宽度连近似都困难；为基于宽度的搜索给出严格复杂度边界，属于理论层面的硬约束而非经验技巧。

- **[Multiscale Scientific Machine Learning Needs Scale-Resolved Evaluation and Design](http://arxiv.org/abs/2612.25079v1)**
  Y. Bao, X. Zhang, M. L. Gao 等（cs.LG, cs.CE, math.DS）
  批评多尺度科学机器学习普遍用 RMSE 与 SSIM 这类聚合分数比较，主张采用尺度分辨的评估与设计。**与超声无量参考/结构保真评价同属"聚合指标掩盖失效尺度"的问题**，是评价方法论上最值得引用的一篇（本文非超声工作）。

- **[Understanding and Computing Spatial Frequency Masks in SASNet](http://arxiv.org/abs/2612.25056v1)**
  Haoan Feng（cs.CV）
  SASNet 学习在平滑区衰减高频、在纹理区保留高频的空间掩码，但每步训练都需评估并微分第二个网络；本文提出从目标相位一次性计算输入掩码，显著简化训练。空间频率选择性与散斑抑制中"压噪声、保纹理"的权衡直接对应，属可迁移的技术路径，非超声结果。

- **[AnchorOpt: Structured Runtime Optimization in Agent Harnesses](http://arxiv.org/abs/2612.25069v1)**
  W. Sun, T. Gyaltsen, R. Liu 等（cs.AI, cs.CL, cs.LG）
  指出工具调用、持久状态修改与错误恢复等运行时决策相互耦合，干预位置决定了可观测与可执行的内容，因而需要联合优化；对构建长流程智能体框架有实践价值。

- **[Estimating LLM Serving Latency Near and Beyond the Training Data](http://arxiv.org/abs/2612.25078v1)**
  Y. Moslem, J. D. Kelleher（cs.PF, cs.DC, cs.LG）
  量化在 GPU、模型或部署配置偏离训练数据时延迟估计误差如何变化；对端侧/近端部署选型有直接参考价值，但论文局限于延迟估计，未涉及影像推理链路。

### 📊 应用（垂直领域、多模态、安全）

- **[SafeUMM: Safety Alignment of Unified Multimodal Models with Learned Refinement and Utility-Aware Rewards](http://arxiv.org/abs/2612.25141v1)**
  V. Nguyen, C. Tran, A. Nguyen 等（cs.CV, cs.CL）
  指出用 GRPO 加安全奖励直接同时优化理解与生成任务会带来问题，提出学习式精修与效用感知奖励的安全对齐；对统一多模态模型的训练目标设计有参考价值。

- **[CPGLM: An Agentic Workflow for Drafting Clinical Practice Guidelines](http://arxiv.org/abs/2612.25099v1)**
  X. Zhong, K. Lyu, A. H. Alzahrani（cs.AI）
  将临床指南的证据检索、筛选、评价、综合、推荐形成与文稿准备组织成智能体工作流，并以"最小重要差异"作为上下文，替代不适宜的自由生成；临床场景中"证据可追溯"的设计原则值得医学影像应用借鉴。

- **[NavMoments: Benchmarking Open-World Navigation Reasoning in Vision-Language Models](http://arxiv.org/abs/2612.25045v1)**
  Z. Jiang, X. Liu, Y. Kuang 等（cs.CV, cs.RO）
  批评室内仿真缺乏真实视觉复杂度、真机试验难扩展、episode 级成功率会掩盖单步决策错误，提出以决策时刻为单位评测 VLM 导航推理；分步诊断优于聚合指标的思路，与本领域无参考评价的诉求一致。

## 3. 研究趋势信号

今日投稿中，"聚合指标不够用"是反复出现的主题：多尺度科学 ML 明确批评 RMSE/SSIM 这类总分掩盖尺度失效，NavMoments 指出 episode 级成功率掩盖单步错误，LLM-as-a-judge 工作要求对评测分数本身做偏差修正，RoboRSIBench 则区分真实能力提升与窄轨迹记忆。与之并行的是对"只恢复可见/预设部分"的质疑——MapSplat 越过可见面，OSKA 取消预设骨架 schema，SELFPro 摆脱预定义资产。此外，质量体系进入可审计阶段（"Lossless Is Not a Benchmark Score"的存储审计）与面向权重空间的基础模型（Theta）同时出现，提示未来评价可能更多采用分尺度、可追溯、可审计的证据形式，而非单一数值指标。

## 4. 值得精读

1. **[MapSplat: Feed-Forward Geometry Beyond Visible Surfaces](http://arxiv.org/abs/2612.25145v1)** — 明确把"前馈网络只能预测各视图可见表面（2.5D）"作为问题陈述，直接对应超声/声学成像中阴影与遮挡区域无法被观测这一根本限制；其超越可见面的建模思路是三条重点方向（重建、结构保真）中最具迁移价值的方法论。
2. **[Multiscale Scientific Machine Learning Needs Scale-Resolved Evaluation and Design](http://arxiv.org/abs/2612.25079v1)** — 系统论证为何不能以单一聚合分数评估多尺度模型。鉴于本方向评价常被 PSNR、SSIM 主导，这篇提供"尺度分辨评价"的立论框架，适合作为设计无参考质量评价与结构保真的方法学依据。
3. **[Theta: A Foundation Model of Neural Networks](http://arxiv.org/abs/2612.25075v1)** — 首个直接编码/解码权重的基础模型（200M–3B）且无标签预训练，若成立将影响模型压缩、合并与诊断的整套工具链；同时配读 [BanDiT](http://arxiv.org/abs/2612.25139v1) 可理解"一次剪枝适配任意预算"在部署侧的互补价值。

> 补充说明：本日 50 篇投稿中**未检索到超声去噪、超声射频/IQ/通道数据波束形成重建、或超声无参考质量评价的直接工作**，上述"医学影像/结构保真"栏目均为跨任务可借鉴的方法与评价框架，其原文并未在超声数据上验证。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*