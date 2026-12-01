# ArXiv AI 研究日报 2026-12-01

> 数据来源: [ArXiv](https://arxiv.org/)（AI、机器学习、视觉、影像与定量生物）| 共 50 篇论文 | 生成时间: 2026-12-01 16:05 UTC

---

# ArXiv AI 研究日报（2026-12-01）

## 1. 今日速览

今日 50 篇投稿中**没有直接以超声去噪、超声重建或超声图像质量评价为主题的论文**，超声方向无新增成果可报，因此本日报不虚构相关进展。与超声最接近的信号来自医学影像与图像恢复：病理图像的多特征融合分类（#26）、医学稠密预测的视觉上下文学习（#40 属机器人方向，实际为 #30）、少样本去噪器适配（#31，通用去噪方法，**尚无超声验证**）。泛 AI 方面，今日亮点集中在世界模型与具身 4D 建模（#9、#29、#49）、智能体评测与可靠性（#16、#21、#45、#50）、LLM 隐私与安全（#44、#2）以及端侧大模型部署（#18）。优化理论侧，#6 首次给出 Muon 相对 SGD 的复杂度分离，是较强理论信号。

## 2. 重点论文

### 🩺 超声去噪、重建与质量评价

> 今日**无**超声去噪、超声重建或超声无参考质量评价的投稿。以下为唯一与医学图像/图像恢复相关的延伸阅读，均**不构成超声成果**，请勿误引。

- **[ABD-TDA: Attention-Based Deep and Topological Feature Fusion for Histopathological Cancer Classification](http://arxiv.org/abs/2611.41840v1)**
  F. Ahmed | cs.CV, cs.LG
  将 ViT 自注意力与拓扑特征显式融合，用于组织病理分类，针对形态与结构差异大的癌种；其“显式结构表征”思路对超声结构保真评价有借鉴意义，但未涉及超声数据。

- **[Shrink by the Tail, Cap by the Mean: Per-Crop Dosing for Few-Shot Denoiser Adaptation](http://arxiv.org/abs/2611.41823v1)**
  M. Wattad, T. Shor, A. M. Bronstein | cs.AI
  指出仅用 4 对标注适配新相机去噪器时整体 PSNR 上升但大量 crop 变差，提出逐 crop 剂量控制以保护受损区域。这直接对应“平均指标掩盖局部退化”的问题，与无参考质量评价和跨设备稳健性高度相关；论文本身为通用去噪，**未见超声验证**。

- **[General-purpose Medical Dense Prediction via Visual In-context Learning](http://arxiv.org/abs/2611.41825v1)**
  Y. Bo, P. Koniusz, H. Zhang | cs.CV
  提出通用医学稠密预测任务，用配准感知的上下文学习适配多任务；可作为超声分割/重建类稠密任务的迁移框架参考，但未包含超声实验。

### 🧠 大语言模型（架构、训练、对齐、评估）

- **[Millie 2: Streaming a 177-Billion-Parameter Language Model on Phones at Million-Token Context](http://arxiv.org/abs/2611.41874v1)**
  B. Krause | cs.CL, cs.LG
  在 12GB 内存手机上流式运行 177B 参数、百万 token 上下文模型（压缩权重与注意力数据占 69.5GB），报告 iPhone 18 Pro 上 14.1/9.9 tokens/s；端侧部署的强工程信号。
- **[When and Why Muon Wins: A Complexity-Theoretic Separation from SGD](http://arxiv.org/abs/2611.41906v1)**
  H. Tao, D. Yu, D. Zou et al. | cs.LG, cs.AI, cs.CL
  在经典欧氏光滑与有限方差假设之外，首次给出矩阵符号类优化器相对 SGD 的复杂度理论分离，为 Muon 的实证优势提供解释。
- **[Prefix-LM: Prefix-Invariant Transformers for Width-Adaptive Progressive Inference](http://arxiv.org/abs/2611.41819v1)**
  R. Zaccone, A. Trost, M. Bravo et al. | cs.LG, cs.AI
  针对 token 难度不均，提出前缀不变的宽度自适应渐进推理，按需分配计算。
- **[Train Once, Transfer Where? Better Alignment Does Not Mean Better Probe Transfer](http://arxiv.org/abs/2611.41870v1)**
  E. D. Alpman, H. O. Altun | cs.LG, cs.CL, cs.CR
  跨 4 个模型族 6 个模型检验只读线性探针的无监督迁移，发现对齐更好并不等于探针迁移更好——对安全监控复用是重要的反面证据。

### 🤖 智能体与推理（规划、工具使用、评测）

- **[Seen Is Set in Stone: Do LLM Agents Know When Not to Look?](http://arxiv.org/abs/2611.41883v1)**
  D. Zhang | cs.CL
  构造“阅读即不可逆”的测试环境（可回退一次时间，但读过的记录恒为真），检验智能体是否识别观测的不可逆性；直击“观测无害”的基准假设。
- **[MExAS: Measuring Exhaustive Agentic Search](http://arxiv.org/abs/2611.41869v1)**
  L. D. Zhang, D. Roth, T. Wolfson | cs.AI, cs.IR
  提出穷尽式智能体检索的度量，要求找出大规模语料中**所有**相关答案，弥补现有 agentic search 工作的空白。
- **[Nothing Is Harder Than Nothing, Until You Write It Down: Absence Conventions in Stateful Tool Use](http://arxiv.org/abs/2611.41768v1)**
  M. Šuppa, J. Kopčan | cs.CL, cs.AI
  LeaveItOutBench 系统测试省略字段、空/假值、显式 null 与默认值在有状态函数调用中的处理，暴露约定层面的薄弱点。
- **[Estimating the agent actions that no log recorded: six conditions for capture-recapture over incomplete logs](http://arxiv.org/abs/2611.41784v1)**
  C. Theodoro | cs.AI
  用捕获–再捕获方法从不完整日志中估计漏记的智能体动作，并给出六项（预注册）条件；为审计完整性提供统计工具。
- **[Reciprocal World Models: Mutual Refinement of Planning and Imagination](http://arxiv.org/abs/2611.41827v1)**
  Y. Dong, F. Wu, Y. Sha et al. | cs.AI, cs.CV
  让新出现的视觉证据反过来修正已固定的动作，实现规划与想象互促。

### 🔧 方法与框架（新技术、基准、效率）

- **[Scal ing Up Nonlinear Constraint Enforcement in Neural Networks via Adaptive Screening](http://arxiv.org/abs/2611.41793v1)**
  A. Goertzen, J. Bae, N. Azizan | cs.LG
  Screened HardNet++ 用自适应筛选缓解大约束数下迭代约束执行层的开销。
- **[(QFrBLiMa: a Quebec French Benchmark of Regional Linguistic Markers](http://arxiv.org/abs/2611.41884v1)**
  N. Chaoui, R. Khoury | cs.CL
  魁北克法语区域性语言标记的对比基准，补足区域变体评测。
- **[Computational Complexity of Data-Driven Configuration for Integer Programming, Clustering, and Learning Algorithms](http://arxiv.org/abs/2611.41887v1)**
  D. Sharma | cs.LG
  研究整数规划、聚类与学习算法在数据驱动配置下的最优配置计算难度。
- **[Optimal Learning of Logical Semantics from Data](http://arxiv.org/abs/2611.41815v1)**
  A. Tiwari, A. G. Gray, J. Lenchner et al. | cs.LG
  以可实现演绎闭包刻画模板下可学习的逻辑语义，给出最优学习刻画。

### 📊 应用（垂直领域、多模态、生成）

- **[Semantic Forcing: Unfolding Semantic Evolution for Streaming Interactive Video Generation](http://arxiv.org/abs/2611.41909v1)**
  X. He, R. Wang, H. Chen et al. | cs.CV
  针对流式交互视频生成的跨事件跳变与事件内重复问题，显式建模语义演化。
- **[LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control](http://arxiv.org/abs/2611.41903v1)**
  S. Han, B. Li, S. Wang et al. | cs.CV, cs.RO
  联合预测外观与 3D 几何的具身 4D 世界模型，采用循环计算与相机–动作对齐控制。
- **[Terrain-Grounded Imagination: A Recipe for Training Perceptive Legged Locomotion through a World Model](http://arxiv.org/abs/2611.41771v1)**
  M. Heyrman, M. Hutter | cs.RO, cs.LG
  用学习到的可微世界模型减少感知足式运动训练中的仿真器查询次数。
- **[Scaling Mixture-of-Experts Image Generators with Better Representations](http://arxiv.org/abs/2611.41781v1)**
  J. Liu, W. Xiong, R. Liang et al. | cs.CV, cs.AI, cs.LG
  指出视觉生成器在同等激活比例下加专家收益有限，转而以更好表征驱动 MoE 扩展。
- **[LLMs Leak Secrets Through Unrelated Outputs](http://arxiv.org/abs/2611.41785v1)**
  K. Bhardwaj, Y. Kaya, C. Kruegel et al. | cs.CR, cs.AI
  证明上下文中的秘密会扰动无关任务的 token 概率分布，形成推理时统计侧信道，挑战“不重复即安全”的隐私假设。
- **[Dahlia: An MLLM-Based Metric for Fine-Grained Text-Audio Alignment in Text-to-Audio Generation](http://arxiv.org/abs/2611.41822v1)**
  S. Koyama, H. Nishimaki, K. Seno et al. | cs.LG
  指出 CLAPScore 类嵌入相似度不适合细粒度语义对齐，提出 MLLM 细粒度评估指标。

## 3. 研究趋势信号

今日投稿呈现三条较清晰的脉络：一是**世界模型与具身模拟的相互修正**（#9、#29、#49），从单向“动作→想象”转向想象反馈规划；二是**智能体的“非能力”评测**——不可逆观测、遗漏字段、穷尽检索、日志完整性，评测对象正从任务成功率扩展到约定与审计层面；三是**平均指标掩盖局部退化**的意识在去噪与生成评估中同时出现（#31、#22、#32）。对超声方向而言，值得一提的是跨设备/少样本适配与逐区域剂量控制的方法论，以及端侧流式推理的工程路线，但**今日无一篇提供超声数据验证**，需待后续检索确认。

## 4. 值得精读

1. **[Millie 2](http://arxiv.org/abs/2611.41874v1)** — 177B/百万上下文在 12GB 手机上的完整流式方案，若要在超声设备端部署大模型，其压缩与流式策略是最具参考价值的工程范本。
2. **[Shrink by the Tail, Cap by the Mean](http://arxiv.org/abs/2611.41823v1)** — 直接讨论“整体指标改善但局部恶化”的少样本去噪适配，与超声无参考质量评价和跨设备稳健性的问题结构高度同构。
3. **[When and Why Muon Wins](http://arxiv.org/abs/2611.41906v1)** — 少见的严格理论分离结果，适合关注预训练优化器选择的读者完整阅读。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*