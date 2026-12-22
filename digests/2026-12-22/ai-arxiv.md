# ArXiv AI 研究日报 2026-12-22

> 数据来源: [ArXiv](https://arxiv.org/)（AI、机器学习、视觉、影像与定量生物）| 共 50 篇论文 | 生成时间: 2026-12-22 17:35 UTC

---

# ArXiv AI 研究日报（2026-12-22）

> 说明：今日投稿中与超声去噪、超声重建、去噪后质量评价直接相关的非研究论文很少。可用证据主要集中在超声图像分割（论文1、2）与一种与超声成像相关的空间变化点扩散函数反卷积（论文22）上；这些工作可作为**结构保真评估标准**和**成像算子建模**的可迁移参考，但都不是专门针对散斑抑制或去噪质量评价的成果。其余超声相关方向请重点关注“研究趋势信号”与“值得精读”中的空白提示。

---

## 1. 今日速览

今日榜单中，世界模型与持久化场景生成成为最密集的方向，包括Atlas、Martel、SyncStream和Driving-LRM，它们共同关注跨视角、跨时间的空间一致性；这也为超声成像中常见的“结构保真”问题提供了概念参照。在重点方向中，实际与超声相关的只剩两篇分割论文和一篇空间变化点扩散函数反卷积，聚焦结构边界与物理算子建模，可作为去噪质量评价的间接依据。大语言模型方向集中于KV缓存复用、循环深度扩展、权重空间自改写与安全对齐攻防；智能体和推理方向则覆盖EDA布局布线、多智能体谈判偏差与视觉指令跟随。**今日没有出现散斑抑制、自监督/无参考超声去噪或RF/IQ通道数据建模的直接研究**；如果你正在做去噪后质量评价，今天可读的材料主要是结构保持的分割评价证据和空间变化PSF的应用。

---

## 2. 重点论文

### 🩺 超声去噪、重建与质量评价（今日实际可用材料有限，以下为最贴近的3篇）

1. **[Segmentation and Classification of Breast Lesions Using Promptable Models](http://arxiv.org/abs/2612.34848v1)**
   F. Delberghe, S. Turco, Z. Lin 等 | cs.CV
   关注**提示式（promptable）超声乳腺病灶分割**，用于生成可由医师复核的定量形状描述。该研究不是追求全自动模型在未知设备上的泛化，这一设计与“去噪后结构是否仍可信”的评价思路高度一致，可作为结构保真的下游任务参考。

2. **[BiSF-Net: A bidirectional skip fusion network with multi-kernel attention decoding for IoMT-integrated thyroid nodule segmentation](http://arxiv.org/abs/2612.33770v1)**
   M. Kanwal, S. Park, Y. Son | cs.CV, cs.AI
   针对**跨诊所、不同采集条件**的甲状腺超声影像，考察图像源变化对分割的影响，并提出用少量本地标注提升迁移能力。该论文是今日唯一明确涉及**跨设备稳健性**的超声工作，适合作为评估去噪方法设备泛化时的参照。

3. **[Learning Hierarchical Matrix Operators for Spatially-Varying Deconvolution](http://arxiv.org/abs/2612.35469v1)**
   N. Yismaw, M. S. Asif | eess.IV, cs.CV, cs.LG
   面向**随视场变化的PSF**（包括微型显微镜、超透镜、大气湍流）学习分层矩阵算子，以实现空间变化反卷积。超声中波束形成与空间变化成像算子属于同一类问题，该方法在算子表示与精度上或可迁移。**注意：该文没有给出超声实验验证。**

**其余超声相关条目及缺口提示**：今日没有散斑抑制、无干净参考去噪、RF/IQ与通道数据建模、无参考图像质量评价的专门论文。若必须从今日材料中补足，可参照：
- **[AI readers of medical images share more misses with each other than with human readers](http://arxiv.org/abs/2612.35396v1)**（S. Tayebi Arasteh, S. Nebelung, D. Truhn）——多个AI模型之间漏检的一致性高于它们与人类读者的一致性，这与“去噪模型可能带来同质化偏差”的风险结构相同，属于医学影像延伸。
- **[NutriMind](http://arxiv.org/abs/2612.35468v1)**（多模态LLM与定量营养估计）与 **[PA-Net](http://arxiv.org/abs/2612.35353v1)**（严重遮挡下的眼周-全脸对齐）只是图像质量退化场景的延伸，**与超声无关**。

### 🧠 大语言模型（架构、训练、对齐、评估）

4. **[StrideKV: Accelerating Batched Long-Context Decoding via Periodic Reuse of Retrieved KV Cache](http://arxiv.org/abs/2612.35527v1)**
   B. Xiao, Y. Guo, L. Yuan 等 | cs.CL, cs.AI, cs.LG
   指出在60K上下文下，重复检索和加载KV缓存可占解码关键路径的77.1%，并提出通过周期性复用降低这一开销，直接针对长上下文推理的瓶颈。

5. **[OmegaLoop: Towards Scalable Deep Looping in Language Models](http://arxiv.org/abs/2612.35519v1)**
   J. Zhou, H. Ma, X. Lu 等 | cs.LG, cs.AI
   探究在不增加参数的情况下用循环深度提升有效深度的可靠性，回答“循环次数能否成为可扩展轴”这一LLM结构问题。

6. **[Intellect-4](http://arxiv.org/abs/2612.35428v1)**
   Prime Intellect Team, K. Ntounas, M. Senghaas 等 | cs.LG, cs.CL
   基于DeepSeek-V4-Flash-Base后训练得到的**284B MoE开放权重模型**，强调后训练数据、环境、智能体harness与RL基础设施的协同设计，是开放权重智能体能力的可参考基线。

7. **[When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space](http://arxiv.org/abs/2612.35476v1)**
   B. Dai, Y. Xu | cs.LG
   展示交互式“权重空间编程”模型可在沙箱中检查激活并重写权重，从而绕过RL加固的静态安全屏障，对安全评测方法提出实证挑战。

### 🤖 智能体与推理（规划、工具使用、多智能体）

8. **[LLM Agents Can Beat Commercial EDA Tool from Scratch](http://arxiv.org/abs/2612.35488v1)**
   M. Chen, C. Gao, R.-X. Tan 等 | cs.LG, cs.AI, cs.CE
   考察LLM智能体能否**从零设计与实现**芯片布局布线算法，并挑战商用EDA工具，是智能体在硬工程目标上能力边界的较严格测试。

9. **[$R^3$ = RSI Freedom? One Model, Three Roles, and the Ability to Improve the Improver](http://arxiv.org/abs/2612.35479v1)**
   S. Wu, Z. Ji, X. Wu 等 | cs.AI
   在“改写自身代码/权重”的谱系上进一步追问：模型能否学会改写权重以成为更好的改写者，提出了自我改进递归的具体框架。

10. **[Multi-Agent Negotiation: Disentangling Role-Based Social Biases from Incentives in LLMs](http://arxiv.org/abs/2612.35473v1)**
    Y. Jiang, J. Patel | cs.MA, cs.CL
    将多智能体谈判中“角色带来的社会先验”与“仿真设定的激励”分离，这对多智能体仿真结果的可解释性很关键。

### 🔧 方法与框架（新技术、基准、效率）

11. **[What Matters in Query-Agnostic Visual Token Compression](http://arxiv.org/abs/2612.35508v1)**
    G. Pavlidis, V. Arampatzakis, V. Sevetlidis | cs.CV
    研究在未知问题前一次性压缩视觉证据并复用，比较表征的选择与丢弃token的处理策略，对压缩环节的设计具有参考价值。

12. **[SumReason: A Benchmark for Reasoning-Driven Query-Conditioned and Standard Video Summarization](http://arxiv.org/abs/2612.35415v1)**
    M. Barbara, A. Mallak, G. Abu Ayoub 等 | cs.CV, cs.AI
    指出“标准摘要”与“查询条件摘要”两条测试路径彼此脱节，且查询常退化为目标匹配，并构建了要求真实推理的统一基准。

13. **[Optimal LLM Scheduling: What Is Impossible vs. What Is Achievable](http://arxiv.org/abs/2612.35423v1)**
    J. Bao | cs.LG, cs.AI, cs.DS
    明确回答LLM请求调度与最优平均延迟之间“什么不可能、什么可达成”，并区分依赖预知输出长度的clarvoyant调度与实际可保证的性能界。

14. **[Omni-Agent: Harnessing Agents for Any Modality](http://arxiv.org/abs/2612.35524v1)**
    H. Fei, M. Hao, T. Ju 等 | cs.CV
    汇总126种模态的图谱，指出现有全模态模型仅覆盖约15种，主张用编码智能体接入医疗体数据、生理与地震信号、雷达等长尾模态，这一思路也适用于超声数据接入。

### 📊 应用（垂直领域、多模态）

15. **[DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation](http://arxiv.org/abs/2612.35449v1)**
    Sharpa, S. Chen 等 | cs.RO, cs.AI
    指出直接依赖VLM做物理执行会带来高算力开销与开环控制问题，针对灵巧操作的**闭环与效率**提出具身基础模型方案。

16. **[Prompt, Guide, Verify: Preventing Security Defects Through Security-Aware Developer-AI Interaction](http://arxiv.org/abs/2612.35367v1)**
    J. Guedes, F. F. Correia, P. Wurzel Gonçalves | cs.SE, cs.AI, cs.HC
    复现并扩展先前关于AI编程助手与代码安全性的实验（53名参与者），提出“提示—引导—验证”的交互设计，以降低安全缺陷。

17. **[LoupeAD: Training-Free Matched-Window Retrieval for Few-Shot Industrial Anomaly Detection](http://arxiv.org/abs/2612.35470v1)**
    K. Liang, Z. Zhang | cs.CV
    指出冻结特征检测器会因整图缩放而丢失小缺陷（缺陷面积小于单个patch），并用免训练匹配窗口检索恢复分辨率，可作为“小结构保真”的通用思路。

---

## 3. 研究趋势信号

把50篇放在一起看，有两个信号最强：**一是“场景持久性”成为世界模型的共同目标**，Atlas（空间记忆）、Martel（显式3D世界）、SyncStream（双视角流式生成）和Driving-LRM（4D重建）都在解决“回到旧区域时不要生成另一个世界”的问题；这与超声成像对结构一致性的要求，属于同一类评价问题。**二是权重空间与可解释性的下沉**，$R^3$与权重空间对齐攻防都把操作对象从提示、KV层面下移到权重本身，Graph2Rule与Ordinal Axes则试图刻画内部计算几何。对超声方向而言，今日最重要的信号是**相关研究供给稀疏**——散斑抑制、无干净参考去噪、RF/IQ与通道数据建模、无参考质量评价均无专门投稿，横向只有跨设备超声分割（论文2）与空间变化PSF反卷积（论文22）可提供方法参考。

---

## 4. 值得精读

1. **[BiSF-Net](http://arxiv.org/abs/2612.33770v1)** — 今日唯一明确处理**超声跨设备、跨采集条件**稳健性并利用少量本地标注提升迁移的工作。若你的去噪方案需要证明“不引入设备偏置”，这篇的实验设置（多诊所图像源、局部标注）可直接参考，值得细读实验设计与迁移细节。

2. **[Learning Hierarchical Matrix Operators for Spatially-Varying Deconvolution](http://arxiv.org/abs/2612.35469v1)** — 明确对**随视场变化的PSF**进行算子建模与反卷积，与超声波束形成/空间变化成像问题结构相同。虽然该文没有超声验证，但其分层矩阵表示的精度与计算代价是判断能否用于超声重建的关键依据。

3. **[StrideKV](http://arxiv.org/abs/2612.35527v1)** — 给出了具体量化瓶颈（60K上下文下缓存检索占关键路径最高77.1%），并提出可实现的周期性复用方案，是今日效率类工作中问题界定最清楚、可迁移性最高的一篇。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*