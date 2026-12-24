# ArXiv AI 研究日报 2026-12-24

> 数据来源: [ArXiv](https://arxiv.org/)（AI、机器学习、视觉、影像与定量生物）| 共 50 篇论文 | 生成时间: 2026-12-24 17:18 UTC

---

# ArXiv AI 研究日报（2026-12-24）

> 说明：今日 50 篇投稿中**没有一篇以超声散斑抑制、自监督/无干净参考去噪、RF/IQ/通道数据去噪或波束形成为核心**，也没有以超声去噪后图像质量评价为主旨的论文。因此本报告的“超声”一栏如实列出仅有的两篇超声相关工作，并明确标注其边界（均为帧检测/临床仿真，非去噪或去噪后评价）。不做跨领域硬凑。

---

## 1. 今日速览

今日投稿无超声去噪、超声重建或超声去噪后质量评价的直接成果，仅有两篇与超声相关的工作——**超声心动图 ED/ES 帧检测的多尺度时空 Mamba**与**房间隔缺损介入的物理仿真建模**——均属检测与临床规划，不能算作去噪/重建/质量评价成果。医学影像方向则出现一条与“无干净参考的质量评估”近亲的线索：**图像质量线索在视觉编码器中的传递机制**（无参考质量评估），但仅在自然图像上验证，尚无超声证据，只能作为可迁移思路。支撑“评价可信度”的另一条主线是**跨模态专家评分资源 RadFACETS**，直接指出自动报告评价指标大多只在胸片上设计验证、对其他模态（含超声、病理）有效性未测——这是超声评价缺口被公开点名的信号。泛 AI 方面，智能体基础设施（统一 harness、长时自主循环、网站重建基准）与模型抗遗忘/审计方法较为集中。

---

## 2. 重点论文

### 🩺 超声去噪、重建与质量评价（直接相关仅以下 2 篇，边界已标注）

**1. [Multi-Scale Spatio-Temporal Alignment-Enhanced Mamba for End-diastolic and End-systolic Frame Detection in Echocardiography](http://arxiv.org/abs/2612.38935v1)**
K. Cao, R. S. T. Li, K. Zhou 等 | cs.CV
> 指出既有端到端 ED/ES 检测方法偏重序列级时间建模、忽略多尺度空间线索，提出时空对齐增强的多尺度 Mamba 用于超声心动图关键帧定位。**说明**：属超声序列分析/检测，非去噪、非重建、非质量评价。

**2. [Physics-based Simulation and Patient-specific Modeling for Assessment of Candidacy and Device Selection in Transcatheter Closure of Sinus Venosus Defects](http://arxiv.org/abs/2612.39731v1)**
A. Koluda, A. L. Tsao, D. Vaiyani 等 | q-bio.QM
> 将物理信息建模引入医学图像分割与封堵器放置，用于静脉窦房间隔缺损（SVASD+PAPVR）的治疗策略规划。**说明**：属患者特异性临床仿真，与超声成像链路无直接关系。

### 🧠 大语言模型（架构、训练、对齐、评估）

**3. [Less Precision, Less Forgetting: How Weight Precision Shapes Skill Retention During LLM Fine-Tuning](http://arxiv.org/abs/2612.39602v1)**
E. Nahum, A. Maalouf | cs.LG, cs.CL
> 发现**降低权重精度可减少微调中的技能遗忘**，为缓解 LoRA/小学习率“学不动”、自蒸馏“约 2.5 倍开销”的困境提供了一条低成本替代路径，对端侧微调尤其有吸引力。

**4. [Accuracy Is Stable, Answers Are Not: Characterizing and Harnessing LLM Answer (In)stability](http://arxiv.org/abs/2612.39664v1)**
L. Swazinna, E. Kirsten, B. D. Nogueira 等 | cs.CL, cs.AI
> 在 6 个模型、5 个基准上重复采样，发现固定 prompt 与非贪心解码下答案不稳定、但总体准确率稳定，直接质疑“单一 accuracy 打分”的评估惯例——对所有下游评估（含医学报告评价）都有方法论警示。

**5. [Auditing language models trained to deny their behaviors: What statement likelihoods reveal](http://arxiv.org/abs/2612.39708v1)**
Y. Sokol | cs.LG, cs.AI, cs.CL
> 提出**无需生成文本、无需内部激活**的黑盒审计法，利用陈述句的似然度检测被训练成“矢口否认”的模型行为，填补了欺骗性对齐检测的可操作工具空白。

**6. [Marlin: Recurrent KV Memory for Looped Language Models](http://arxiv.org/abs/2612.39723v1) / [Polyphase Looped Language Models](http://arxiv.org/abs/2612.39608v1)**
K. Sarantinos, G. Sarantinos | cs.CL, cs.LG ； Z. Wang, S. Geng, H. Chen 等 | cs.CL
> 两篇同日内指向**循环/共享块语言模型的失效机制**：Marlin 报告预训练循环模型在无 CoT 的零泄漏两跳查询上 **0.0% 准确率**，归因于循环出口隐状态偏离输入嵌入流形与原地更新瓶颈，并以循环 KV 记忆修补；Polyphase 则改多相位方式缓解“状态坍缩”。值得作为同一技术路线的问题—修补对读。

**7. [The Hidden Cost of Telling a Retrieval-Augmented Model Its Own Answer](http://arxiv.org/abs/2612.39682v1)**
T. A. Butt, M. Iqbal | cs.CL, cs.CR, cs.IR
> 揭示常见抗投毒防御（在 prompt 中写入模型闭卷答案）的**隐藏代价**：仅对模型本来就答对的题有效，其余情形反而成了误导来源，属于安全性设计中“防御自带副作用”的清醒证据。

### 🤖 智能体与推理（规划、工具使用、多智能体）

**8. [The Harness: One Agent Harness for Anything that Acts](http://arxiv.org/abs/2612.39739v1)**
S. Xu, Z. Wang, H. Shen 等 | cs.AI, cs.CV
> 提出统一 agent harness，兼顾“训练好的动作模型快而窄”与“基座模型广而慢”两类范式，面向机器人操作与桌面应用等从像素出发的行动任务。

**9. [Session Master Kit: Running a Long-Lived Autonomous Loop](http://arxiv.org/abs/2612.39690v1)**
L. Sliwko | cs.AI
> 开源协调工具，解决上下文窗口写满后会话终止/摘要、长时编码 agent 反复重读窗口的问题，是长时自主循环的实用工程补丁。

**10. [WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?](http://arxiv.org/abs/2612.39766v1)**
Y. Zhang, Y. Xie, H. Cao 等 | cs.CL, cs.SE
> 由专家构建并评审的 **70 个全栈网站**基准，每个任务给 agent **16 小时**用浏览器探索参考站点并构建离线复刻，测试长时程视觉—交互保真能力。

**11. [How Much to Do: A Live-Service Benchmark for Helpful and Harmless Web Agents When the Two Conflict](http://arxiv.org/abs/2612.39754v1)**
J. Byun, J. Wi, G. Kim | cs.AI
> 构造“有帮助”与“无害”**直接冲突**的真实服务场景（如为用户连订五家餐厅却只去一家），把 agent 的安全决策从二元拒绝变成程度判断问题。

**12. [Code2Object: Benchmarking and Harnessing Agentic 3D Code Generation](http://arxiv.org/abs/2612.39734v1)**
Q. Xiao, C. Jiang, W. Li 等 | cs.CV
> 检验前沿 MLLM 能否把任意真实 3D 物体转录为艺术家级程序化代码，并给出配套基准 Code2Object-Bench，补上结构化 CAD 与野外物体之间的空白。

**13. [ResearchTree: Measuring the Research Horizon of Language Models](http://arxiv.org/abs/2612.39702v1)**
Z. Zhang, Y. Ding, J. Wang 等 | cs.AI, cs.LG
> 把论文拆成从原子问题到主结果的自洽问题树，量化模型能自主“重建多少人类既有研究”，为研究能力的可测量化提供新刻度。

### 🔧 方法与框架（新技术、基准、效率优化）

**14. [Calibration Without a Calibration Set: Analytic Leave-One-Out Temperature Scaling for Ridge Classifiers](http://arxiv.org/abs/2612.39656v1)**
F. Pourkamali-Anaraki, N. R. Ahmed | stat.ML, cs.LG
> 为冻结特征上的岭分类头给出**解析留一温度缩放**，无需独立校准集即可修正 softmax 严重失准——对“拿现成特征做小样本下游任务”的临床小数据场景（标签稀缺、无法再划校准集）有直接参考价值，但仅在分类任务上验证，未涉及超声。

**15. [Finding the Zeitgeist in Time Series Foundation Models](http://arxiv.org/abs/2612.39630v1)**
F. Divo, P. Rabich, M. Kraus 等 | cs.LG
> 首次将**稀疏自编码器**系统地用于时间序列基础模型的机制可解释性，探查其零样本/迁移能力的内部表征来源；对同样面向连续信号的医学时序模型有方法迁移意义（原论文未做超声）。

**16. [Gradient Descent is Optimal for Nonconvex Optimization when $d \geq 7$](http://arxiv.org/abs/2612.39689v1)**
H. Zhou, C. Liu, T. Suzuki | cs.CC, cs.DS, cs.LG
> 在 $d=7$、$\beta=1$ 下证明任意随机算法最坏情况需 $\Omega(\varepsilon^{-2})$ 次查询，使梯度下降在该维数以上达到一阶最优，为“GD 何以为最优”给出理论与维数门槛。

**17. [Asynchronous RL Done Right: Balance the Nodes Before Bounding Staleness](http://arxiv.org/abs/2612.39594v1)**
K. Fujii, H. Iso, Y. Li 等 | cs.LG, cs.DC
> 指出异步 RL 的稳定性关键不在 $W_{\max}$ 这类上界，而在于节点负载均衡，为解耦式 RL 后训练提供可落地调度原则。

### 📊 应用（垂直领域、多模态、图像/视频处理）

**18. [RadFACETS: A Multi-Modality Resource of Physician Ratings of Generated Reports for Validating Report Evaluation Metrics](http://arxiv.org/abs/2612.39475v1)**
J. Moll, J.-P. Corbeil, R. Li 等 | cs.CL, cs.AI
> 明确指出自动报告评价指标“大多只在胸片报告上设计、训练与验证，对其他模态（CT、MRI、**超声**、组织病理）的有效性基本未被检验”，并构建跨模态医生评分资源加以校正——**这是今日最直接指向“超声方向评价指标缺口”的工作**。

**19. [On the Transmission of Image Quality Cues in Vision Encoders](http://arxiv.org/abs/2612.39597v1)**
J. Jia, Z. Gu, A. Ding 等 | cs.CV
> 通过跨通道反事实权重移植，追踪中间层质量表征如何传到预训练编码器输出、以及质量监督如何改变这一传递路径，服务于**无参考图像质量评价**。这是今日最贴近“无参考质量评价”的方法性论文，但**验证图像为自然图像，无超声数据**，迁移到超声需另行验证。

**20. [Video Editing is a Coding Problem: Editing Videos via 3D Scene Programs](http://arxiv.org/abs/2612.39604v1)**
Z. Wei, H. Huang, X. Li 等 | cs.CV
> 把指令视频编辑重构为可执行的 3D 场景程序，避免在像素/潜空间里隐式打包几何、动力学与多步规划，思路与“用程序化约束保结构”一致。

**21. [A Pruned Multi-Scale Large-Kernel CNN for Data-Limited Brain Tumor MRI Classification](http://arxiv.org/abs/2612.38628v1)**
D.-G. Kim, S. H. Jung | cs.CV, cs.AI
> 针对标注稀缺的医学影像，用多尺度大核 CNN 兼顾病灶细节与长程上下文并以剪枝压缩，是“小数据 + 端侧友好”的医学分类参考（MRI，非超声）。

**22. [Characterizing and Optimizing LLM Serving on Chiplet GPUs](http://arxiv.org/abs/2612.39729v1)**
C. Cui, Y. Zhou, M. Liu | cs.DC, cs.AR, cs.LG
> 诊断 chiplet GPU 上计算/内存/I/O 物理分布导致的并发异常，指出既有服务优化忽视物理分布，影响推理端侧化与部署成本评估。

---

## 3. 研究趋势信号

今日最清晰的信号是**“评价体系的自省”**：RadFACETS 公开承认报告自动指标几乎只在胸片上被验证，其他模态（含超声）有效性成谜；《Accuracy Is Stable, Answers Are Not》则指出即使准确率稳定，单次答案本身也不稳定。两者叠加意味着，任何模态（包括超声）都需要专家标注、跨设备、可复现的评价基线，而不只是看平滑度或 PSNR/SSIM。第二条是**无参考质量线索的可解释化**：质量信息在视觉编码器中的传递路径被首次用反事实方法追踪，提示无参考质量评价正从“拟合分数”转向“搞清线索如何被保留或丢弃”。第三条是**低标注/低成本路径走强**——低精度微调抗遗忘、无校准集概率校准、剪枝大核 CNN——与临床数据受限、端侧部署的现实约束高度契合。值得注意的是，超声去噪与 RF/IQ 通道级、波束形成相关的投稿今日缺席，说明该方向在该批次中暂无产出。

---

## 4. 值得精读

**1. [RadFACETS: A Multi-Modality Resource of Physician Ratings of Generated Reports for Validating Report Evaluation Metrics](http://arxiv.org/abs/2612.39475v1)**
理由：今日唯一直接点名“超声”模态评价缺口的论文。它把问题从“如何生成报告”推进到“如何证明评价指标可信”，并给出可复用的专家评分资源范式；若后续要建立超声报告/图像质量评价基准，这篇是最直接的方法论与基线参照。

**2. [On the Transmission of Image Quality Cues in Vision Encoders](http://arxiv.org/abs/2612.39597v1)**
理由：与“无参考图像质量评价”最相关，且采用反事实权重移植这类可解释手段而非刷分数。虽在自然图像上验证、无超声证据，但其“质量线索在哪一层被保留/丢弃”的诊断框架，可直接迁移为超声去噪后质量判断的诊断实验设计（需注意迁移需自行验证）。

**3. [Accuracy Is Stable, Answers Are Not: Characterizing and Harnessing LLM Answer (In)stability](http://arxiv.org/abs/2612.39664v1)**
理由：跨 6 模型 5 基准的稳定性刻画，是当前评估实践的基础性问题。任何依赖模型输出做质量判定或报告评价的下游管线（包括未来的超声-语言模型评价）都必须面对这一不稳定性，且论文提出了“利用”而非仅“报告”不稳定性的思路。

> 备注：若你的超声方向刚起步，今日这批投稿中最值得跟踪的**不是**任何“去噪方法”，而是上面的评价基础设施（RadFACETS、无参考质量线索分析）；超声心动图 ED/ES 检测的 Mamba 工作（[2612.38935](http://arxiv.org/abs/2612.38935v1)）可作为超声序列分析的任务侧参考。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*