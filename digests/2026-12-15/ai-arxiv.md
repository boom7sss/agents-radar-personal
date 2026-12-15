# ArXiv AI 研究日报 2026-12-15

> 数据来源: [ArXiv](https://arxiv.org/)（AI、机器学习、视觉、影像与定量生物）| 共 50 篇论文 | 生成时间: 2026-12-15 10:58 UTC

---

# ArXiv AI 研究日报（2026-12-15）

## 1. 今日速览

今日 50 篇投稿中**没有以超声去噪、超声重建或超声图像质量评价为核心目标的论文**，因此本日报不把通用去噪或医学影像方法当作超声成果来报道。与当前重点最接近的是第 1 篇（声电成像时域平均去噪的统计模型与深度学习基准）、第 2 篇（可自适应分组的医学分割，涉及结构保真）、第 3 篇（少样本医学影像适应中的遗忘问题）以及第 22 篇（CT 可微扫描几何自标定与运动恢复），可作为“结构保真、跨设备稳健性与部署”的延伸参考。其余亮点集中在：世界模型与智能体训练的可追溯性、多轮 LLM 失败的两项机制与诊断研究、MoE 本地并发推理与 KV 驱逐等端侧效率优化工具，以及机器人与 PDE 领域的“通用智能体+专用数值工具”混合路线。

## 2. 重点论文

### 🩺 超声去噪、重建与质量评价（当前重点）

**严格说明：今日没有超声去噪、重建或去噪后质量评价的直接新作。** 以下收录相邻证据，并标注其模态与距超声目标有多远。

- [Denoising Strategies for Acousto-Electric Imaging: Benchmarking Statistical Model and Deep Learning Methods](http://arxiv.org/abs/2612.21952v1) — B. Qi, J. Zhang, Y. Cheng 等 — **与超声最相关**：AE 成像通过超声诱导的电导率调制定位电活动，但 AE 效应弱、信噪比低；该工作对时域平均和深度学习去噪做基准比较，并指出平均法需要重复测量。它直接对应“信噪比低、需要降噪，同时测量次数受限”的问题，但没有给出超声 B 模式或 IQ 数据的散斑与结构保真结果。
- [Med-SeNaTra: Content-Adaptive Grouping for Generalizable Medical Image Segmentation](http://arxiv.org/abs/2612.22310v1) — L. Drole, E. Sadikhov, E. Konukoglu 等 — 把固定空间网格的下采样换成内容自适应分组，但保留解码器恢复细节，针对解剖边界精确描边；这是**结构保真**思路在医学分割上的实现，需要在超声这类散斑强、边界弱的数据上单独验证。
- [Forgetting-Resistant Few-Shot Adaptation in Medical Imaging via Localized Plasticity in Kolmogorov-Arnold Networks](http://arxiv.org/abs/2612.22116v1) — S. Zample, A. S. Sambyal, D. R. Bathula — 用 KAN 局部可塑性在做少样本适应时不对已验收任务进行静默退化；对应**跨设备或跨站点稳健性与端侧适配**诉求，但目前只验证医学影像分类，不含超声。
- [TorchTomo: Differentiable Scan Geometry for CT Self-Calibration and Motion Recovery](http://arxiv.org/abs/2612.22915v1) — M. O. Unal, H. Taşkın, M. Ertas 等 — 可微前向投影和反投影支持旋转中心偏移与患者运动的联合自标定，避免双边缘与模糊；这是“**几何或系统参数未知时的重建**”方法论，与超声波束形成误差标定同源，但模态为 CT。
- [FiberField: Adaptive information theory-guided neural fields for white matter microstructure](http://arxiv.org/abs/2612.22923v1) — A. M. Saunders, G. Rudravaram, E. M. McMaster 等 — 信息论引导的自适应神经场在体素与纤维级同时建模 diffusion MRI 微结构；是噪声扩散测量下**估计结构参数并使用自适应采样**的参考，可用于超声弹性或纤维成像的设计思路。
- [Training-Seed Sensitivity in NeuralBoneReg: A Training-Free Distance-Grid Alternative](http://arxiv.org/abs/2612.22913v1) — H. Amini, S. Kasaei — 报告学习式距离场注册对训练随机种子的敏感性，并给出免训练距离网格替代；对术中配准这类风险较高的临床任务有直接意义，方法可迁移但未在超声上验证。
- [A System Identification Approach to Analyzing T-Wave Amplitude Heart Rate Adaptation](http://arxiv.org/abs/2612.22916v1) — S. Karimi, Z. Koscova, Q. Li 等 — 在心肌梗死检测中用系统辨识解释心率对 T 波幅度的非平稳影响；作为生理信号混杂因素与参数化建模的方法参考。

### 🧠 大语言模型（架构、训练、对齐、评估）

- [Silent Completion: What Language Models Do with Unstated Physical Premises](http://arxiv.org/abs/2612.22952v1) — A. Kautsar, S. Jin — 在四家前沿模型上研究“静默补全”未言明的理想化前提：模型靠默认约定答对，但最终答案评分看不见这一选择。
- [The Metacognitive Anatomy of Multi-Turn Failures in LLMs](http://arxiv.org/abs/2612.22939v1) — G. K.-M. Liu, B. Bogin, S. Xu 等 — 把多轮对话中的上下文丢失、自相矛盾和无法适应等失败归因到元认知缺陷（校准不良、自我评估失灵）；这是少见的、以机制为对象的诊断工作。
- [Code-Switching Ability Emerges From Bilingual Pre-Training](http://arxiv.org/abs/2612.22901v1) — D. Rooryck, S. Kangaslahti, N. V. Nayak 等 — 混语料极少却出现代码转换，追溯其成因到双语预训练本身。
- [Does PROF Fix What It Claims? A Diagnostic Evaluation of Process Consistency Filtering in RLVR](http://arxiv.org/abs/2612.22800v1) — M. H. Chowdhury, S. A. Rani, J. F. Rakhi 等 — 独立复现 PROF-GRPO，用 pass@k 锚点、配对 bootstrap 和跨系列一致性诊断，说明仅平均准确率不足以证明过程奖励过滤有效。
- [Recognition Without Refusal: Latent-Gated Safety Repair for Romanized Hindi and Hinglish in Tiny Aya](http://arxiv.org/abs/2612.22788v1) — D. Gupta — 安全对齐基本只在英语上训练，绕开识别直接拒绝，用潜在门控修复覆盖罗马化印地语与 Hinglish；三裁判面板经人工标签校验，属于刻意为难设下、设计更严格的多语言对齐审计。
- [Neural Learnability and Verifier Information Efficiency of Substructural Logic Under Zero-Code Pretraining Priors](http://arxiv.org/abs/2612.22881v1) — K. Wang — 控制预训练暴露与基准同构性，检验模型是否真正习得线性、仿射等子结构逻辑不变量。

### 🤖 智能体与推理（规划、工具使用、多智能体）

- [Provenance Tracing for World Models: Was This Agent Trained in My World Model?](http://arxiv.org/abs/2612.22953v1) — B. Zhao, X. Wang, F. Boenisch 等 — 提出 DreamPrint，首次让“部署智能体是否源自某世界模型”可被验证；这是世界模型成为训练基础设施后的模型来源审计。
- [From Zero to Evolved: Autonomous Model Development for Self-Improvement with Zevo](http://arxiv.org/abs/2612.22933v1) — H. Yang, S. A. Kogilathota, X. Li 等 — 多智能体把语言模型开发改造成持续、反馈驱动的自改进闭环，而不再由人工研究员主导。
- [Reins: Agentic Autonomous Driving](http://arxiv.org/abs/2612.22840v1) — E. Kirby, E. Ramzi, É. Zablocki 等 — 通用智能体配合简单测试框架和工具，仅从传感器输入就能把驾驶做到有竞争力的水平，用于对照“能写软件却不能开车”的反差。
- [AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots](http://arxiv.org/abs/2612.22959v1) — W. Bao, A. Dao, C. Choudhary 等 — LLM 智能体通过工具感知场景、用解析原语控制机械臂，并常把一个冻结的 VLA 模型当作“又一个原语”；这种混合结构在端到端策略失效处有鲁棒性。
- [ConstructionBench: How Does Collaborative Visual Construction Scale?](http://arxiv.org/abs/2612.22831v1) — J. Cekinmez, A. J. Wu, T. L. Griffiths 等 — 智能体团队协作拼图与 3D 装配的扩展性基准，测量规划、进度追踪与动作协调如何随团队规模变化。
- [Bayesian-RUA: Posterior-Guided Epistemic Control Across Robot-Use Agents](http://arxiv.org/abs/2612.22791v1) — X. Wu, C. Yang, C. Xu 等 — 指出脑控智能体把 RGB-D 反投影与执行反馈当作精确点估计，在深度标定漂移、噪声、掩码误差下单值失败，改用后验引导的不确定性控制。
- [Runtime Monitoring of Robot Behavior with Model-Checked Differentiable Ternary Logic Networks](http://arxiv.org/abs/2612.22822v1) — S. S. Damera, R. Matheu, J. S. Baras 等 — 用信号时序逻辑直接表达任务语义意图做运行时监控；相比为可训练性设计的奖励更贴近真实需求。

### 🔧 方法与框架（新技术、基准、效率）

- [BigRabbit: Concurrent Local MoE Serving with Dynamic Right-Sized Batching](http://arxiv.org/abs/2612.22935v1) — N. Yu, P. Chen, Y. You 等 — 权重超出显存时只驻留专家缓存，并与请求状态争抢内存，导致 decode 吞吐在某点达峰后回落；用动态调整批大小缓解，直接面向消费级 GPU 的端侧自托管。
- [KV-Cheese: Proactive Learned KV Eviction for Long-Horizon Agents](http://arxiv.org/abs/2612.22802v1) — W. Sun, M. Zhao, J. Lu — 长跨度工具型智能体的探索推理与工具观察占常驻上下文三分之二以上，触发前缀缓存反复换入换出；采用主动学习式 KV 驱逐而非压缩量化。
- [Where Zero Coverage Stops Binding: Single-Shot Routing from 0.27B to 4.3B](http://arxiv.org/abs/2612.22896v1) — T. K. Sharma — 把“oracle gap”叙事限定在小模型池：22 个 0.27B–4.3B 指令模型、四个基准上，追问在模型容量受限时路由增益的边界。
- [DeepPCB: Can AI Models Function as Practical PCB Co-Designers?](http://arxiv.org/abs/2612.22897v1) — L. Ashfield, D. Rupawalla — 14 个布局任务、11 个开源硬件设计、107 条由电气工程师定义的判据，测试模型能否真正参与硬件协同设计。
- [AE3-TL: Faster and More Exact Page-Level Table Extraction with a Real-Time Detection Transformer](http://arxiv.org/abs/2612.22892v1) — U. Khan — 在 PubTables-v2 上复跑前优模型，暴露出“单元格数超过 20 的页面准确率从 85% 降到 40%”这一长尾问题，并用实时检测器补上。
- [SeeNN Visualizer: A Holistic Way to Interpret Convolutional Neural Networks](http://arxiv.org/abs/2612.22894v1) — A. Izbassar, L. V. Zerkowski — 面向 HCI 的交互式工具，补足现有解释流水线偏重静态事后归因的交互式、过程性视角；对超声模型的失败分析有参考价值。
- [Interpretability (Propositional and Mechanistic) Needs Behavior](http://arxiv.org/abs/2612.22864v1) — D. C. Friedman, E. Duede — 指出只做机制可解释性来判定模型“信念/意图”的论证缺乏行为锚点，呼吁行为与内部证据并置；方法学立场文，值得作为审稿参照。
- [PreferTripPlan: Benchmarking Preference-Aware Planning with LLMs](http://arxiv.org/abs/2612.22794v1) — M. I. H. Rizvi, S. Dutta, X. Zhu 等 — 把偏好拆成组合、优先级、权衡、情境范围、优化与时间序六类结构来评测规划器，而不是笼统打分。

### 📊 应用（垂直领域、多模态、代码生成）

- [Operator Language Model: a world model of PDEs with the precision of numerical solvers](http://arxiv.org/abs/2612.22806v1) — J. D. Toscano, Q. Jiang, G. E. Karniadakis — 从文字描述、稀疏测量与示例解直接给出接近数值求解器精度的 PDE 解，免去逐问题写代码。
- [LLM Inference as a Learning Rule: Neural Weight Adaptation from Scalar Feedback](http://arxiv.org/abs/2612.22787v1) — Z. Zhao, Y. Yue — 让 LLM 占据优化器位置：读入被评估的权重向量及其标量损失，直接写出下一个完整权重向量。
- [Learning Robust Visual Grounding from Noisy Referring Expressions and Bounding Boxes](http://arxiv.org/abs/2612.21293v1) — H. Zhu, W. Yang, C. Xu 等 — 面向驾驶与医学影像等专业领域，在自然语言指称与框均含噪声的条件下做视觉定位；医学域常连指称标签本身也由专家口头给出，这是噪声标签语境的少数直接证据。
- [Strategic Oscillation, Adaptive Memory, and Variable Neighborhood Search: A Framework for AI-Integrated Optimization](http://arxiv.org/abs/2612.22803v1) — F. Glover, G. Kochenberger, H. Wang — 把策略振荡、自适应记忆与变邻域搜索整合进 AI 参与的优化框架。
- [An Interactive Simulation Benchmark for Sequential Diagnosis of Engineered Systems](http://arxiv.org/abs/2612.22815v1) — F. Compagno, D. Pinto Prieto, J.-C. Kalo 等 — 序贯诊断中每次探测都会改变信息状态，该基准用于容纳这一交互变化。
- [BEP: Enforcing Energy Budgets for Individual Sessions in Adaptive Video Streaming](http://arxiv.org/abs/2612.22795v1) — Y. Qiao, D. Zha, J. Zeng 等 — 固定能耗权重无法直接约束单会话消耗，改用投影式预算执行。

## 3. 研究趋势信号

今日投稿显示三条正在成形的方向。第一，**世界模型从“生成环境”走向“需要被审计的基础设施”**：Provenance Tracing、Just-in-Time Worlds 与 Operator LM 分别在来源验证、即时生成和数值精度给出对应；这是生成与可核查并行发展的信号。第二，**多轮可靠性与“平均指标不够”的方法论要求**：元认知解剖、PROF 独立复现、AE3-TL 的长尾暴露、DeepPCB 由工程师定义判据，都指向同一做法，即用配对检验、分桶指标、长尾切片替代单一总分。第三，**在受限显存下同时服务多个会话的端侧部署**（BigRabbit 的专家缓存与状态争内存、KV-Cheese 的上下文驱逐），以及“通用 LLM 智能体加专用数值/控制原语”的混合架构（AtomHarness、Reins、TAM、Operator LM），后者对超声成像这类需要可解释前处理的场景尤为相关。此外，少样本医学适应中的**遗忘与退化问题**（KAN 局部可塑性、共享参数漂移后的私有修复）开始被当作部署前置条件而非附带指标。

## 4. 值得精读

1. [Silent Completion: What Language Models Do with Unstated Physical Premises](http://arxiv.org/abs/2612.22952v1) — 理由：该文提出的问题比它回答的问题更持久：当评分只看最终答案时，模型未言明的默认约定完全不可见，这会改变我们对物理与科学推理类基准的全部解读；该诊断范式可迁移到医学问答类的固有问题。
2. [The Metacognitive Anatomy of Multi-Turn Failures in LLMs](http://arxiv.org/abs/2612.22939v1) — 理由：它把反复被归纳的多轮退化拆成可定位的元认知组件（校准、自我评估），为后续干预提供作用点，而不是增加更多失败案例。
3. [Denoising Strategies for Acousto-Electric Imaging: Benchmarking Statistical Model and Deep Learning Methods](http://arxiv.org/abs/2612.21952v1) — 理由：这是今日唯一直接处理“弱信号+低信噪比+测量次数受限”的论文，且明确与超声相关的成像过程有关；可作为对照设计：查看其基准是否包含结构保真的指标与无参考评价，并把这些指标引入超声去噪评测。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*