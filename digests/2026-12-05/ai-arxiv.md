# ArXiv AI 研究日报 2026-12-05

> 数据来源: [ArXiv](https://arxiv.org/)（AI、机器学习、视觉、影像与定量生物）| 共 50 篇论文 | 生成时间: 2026-12-05 14:11 UTC

---

# ArXiv AI 研究日报（2026-12-05）

> 说明：本批 50 篇投稿中，**没有任何一篇聚焦超声去噪、散斑抑制、RF/IQ/通道数据或波束形成**。为不虚构超声成果，第一部分改为如实标注该主题的缺位，并将与超声/医学影像邻近的工作单列说明；其余内容严格按原文信息整理。

## 1. 今日速览

今日投稿中没有直接的超声去噪、超声重建或无参考质量评价工作，这一主题在当日样本中处于空缺状态。与超声最接近的是两篇超声相关应用论文：一篇是患者级肺部超声诊断的分层多实例学习（eess.IV），另一篇是实时超声模拟器（physics.med-ph），但二者均不涉及去噪或重建方法本身。当日最集中的方向是扩散/世界模型的效率优化（特征缓存、潜在 token 预算、单步生成、少 GPU 训练）以及机器人学习与 3D 感知。方法层面，注意力稀疏化、投机解码并行化和 JEPA 预训练缩放律值得关注。

## 2. 重点论文

### 🩺 超声与医学影像（当前重点说明）

**本批投稿中缺乏超声去噪/重建/质量评价的直接研究**。以下仅为超声相关应用与医学影像延伸工作，未涉及去噪算法本身。

- **Foundation Model-Enhanced Reliability-Aware Hierarchical Multiple Instance Learning for Lung Ultrasound Diagnosis** — [链接](http://arxiv.org/abs/2612.06082v1)
  Jin Yang, B. Tran, J. Wang et al. — 面向肺部超声患者级诊断的分层多实例学习，处理每例视频片段数量与解剖区域不固定的临床现实问题；属超声临床应用，非去噪。

- **ARUS: A Real-Time Ultrasound Simulator** — [链接](http://arxiv.org/abs/2612.05790v1)
  C. M. Solano-Cordero, N. Encina-Baranda, M. Pérez-Liva et al. — 由患者 CT 实时渲染任意探头位姿的 B 模式心动图，针对肋间-肺气声窗寻找的训练难点；为仿真/教学工具。

- **Dr. SAM3: Towards Generalizable Text-Prompted 3D Medical Segmentation** — [链接](http://arxiv.org/abs/2612.06248v1)
  S. Youn, X. Huang, J. Seo et al. — 指出文本提示医学分割在外部数据集或 CT 预处理变化时会退化，关注跨域泛化；属医学影像泛化延伸，未在超声上验证。

- **Freedom to Group: Gaussian Object Representations for Volumetric Instance Segmentation** — [链接](http://arxiv.org/abs/2612.06273v1)
  P. Büschl, J. Wolleb, E. de la Rosa et al. — 用可学习局部高斯与分组解决 3D 显微中细胞核粘连/碎片化导致计数与形状失真；属体数据实例分割延伸。

### 🧠 大语言模型

- **Linear? Representation? Hypothesis?** — [链接](http://arxiv.org/abs/2612.06321v1)
  B. Heinzerling, K. Inui — 将"线性表示假设"拆解为七类各含不同经验主张的假设框架，有助于厘清可解释性讨论中的概念混用。

- **Learning to Learn Experiential Knowledge** — [链接](http://arxiv.org/abs/2612.06319v1)
  T. Chen, T. Xiao, M. Cao et al. — 研究把先前任务轨迹转成自由文本可复用知识以提升后续任务，直指语言模型跨任务经验积累的薄弱点。

- **Take It with a Grain of Salt: When Watermarking Undermines Uncertainty Quantification for LLMs** — [链接](http://arxiv.org/abs/2612.06243v1)
  M. S. Chauhan, D. Bouchard — 指出水印会改变 token 概率进而干扰基于概率的不确定性量化与幻觉检测，属监管需求与可靠性之间的现实冲突。

- **PLAIDEval: A Prompt-Level Axis-controlled Instruction Dataset for Instruction Following with Uniform Evaluation Verifiers** — [链接](http://arxiv.org/abs/2612.06258v1)
  S. Rosenthal, S. S. Patel, K. Fadnis et al. — 分析 11 个指令遵循基准的约束词汇与打分器差异，提出统一验证器与数据集以提升可比性。

### 🤖 智能体与推理

- **Agentic Geometric Perception** — [链接](http://arxiv.org/abs/2612.06322v1)
  S. Cho, C. H. Song, A. Badki et al. — 让智能体动态组合工具、检查中间结果并从视觉观测恢复 3D 结构与运动，探索"自适应流程"替代固定管线。

- **FireAnt: Efficient on-device agentic phone control** — [链接](http://arxiv.org/abs/2612.06285v1)
  A. Jalalirad, T. Orekondy, A. Torres-Camps et al. — 指出端侧手机智能体效率不能只优化策略，还需改造截图+GUI 这一环境接口，观点务实。

### 🔧 方法与框架

- **LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration** — [链接](http://arxiv.org/abs/2612.06318v1)
  M.-H. Shan, C.-D. Fan, C.-Y. Yang et al. — 针对基于预测的特征缓存存储模块级特征内存开销大的问题，提出更省内存的缓存方案。

- **ScaleTok: How Should Latent Token Budgets Scale for Diffusion Transformers?** — [链接](http://arxiv.org/abs/2612.06314v1)
  Y. Dalva, A. Bansal, A. Pokle et al. — 研究多分辨率/多纵横比原生训练下潜在 token 预算与自注意力二次成本的关系。

- **Not Every Token Deserves Softmax** — [链接](http://arxiv.org/abs/2612.06276v1)
  A. Bick, A. Afzal, R. Waleffe et al. — 在 softmax 与线性注意力的内存-核函数权衡之间寻找中间方案，属注意力效率方向。

- **HeadStart: Verifier-Guided Parallel Drafting for Speculative Decoding** — [链接](http://arxiv.org/abs/2612.06227v1)
  D. Maheshwari, Y. Liu, Y. C. Lin — 让草稿与验证重叠执行，缓解并行草稿仍需串行等待验证的瓶颈。

- **Scaling Laws for End-to-End LeVJEPA Pretraining** — [链接](http://arxiv.org/abs/2612.06223v1)
  A. Z. Liu, H. Sun, Y. Devre et al. — 对 JEPA 类表示学习做系统性缩放律研究，填补该范式此前缺乏规模规律的空缺。

### 📊 应用

- **Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours** — [链接](http://arxiv.org/abs/2612.06312v1)
  J. Xiong, Y. Shen, I. Lourentzou — 以低于 50 GPU 小时的预算从零训练自回归视频扩散世界模型，降低开源研究门槛。

- **IPE: Inverse Physics Engine for Video** — [链接](http://arxiv.org/abs/2612.06280v1)
  N. Chen, B. Liu, J. Zhang et al. — 前馈网络直接从真实视频恢复逐像素运动物理属性稠密图，无需逐场景拟合模拟器。

- **On the use and limitations of large language models in historical scholarship** — [链接](http://arxiv.org/abs/2612.06215v1)
  H. Meding, A. Daugs — 系统讨论幻觉、时代错位、信息现在主义与英格兰中心主义等五类史学使用 LLM 的方法论问题。

## 3. 研究趋势信号

今日信号集中在"效率-保真"的再平衡：扩散与视频生成侧普遍以缓存、token 预算、单步蒸馏和低算力训练压缩成本；注意力侧出现 softmax/线性之外的混合核探索。另一条线是让模型从交互中自治——智能体式几何感知、端侧手机控制、机器人交互导航与梯度对齐多任务学习，均强调环境接口与跨任务迁移而非单一策略优化。用文本化经验做持续学习、以及 JEPA 缩放律，显示"表示空间学习"正被系统化度量。医学影像侧则更关注跨数据集泛化而非基准分数。

## 4. 值得精读

1. **Scaling Laws for End-to-End LeVJEPA Pretraining**（[链接](http://arxiv.org/abs/2612.06223v1)）— 该范式此前缺少系统性缩放研究，其结论可能影响表示学习路线的算力与数据配置决策。
2. **Take It with a Grain of Salt: When Watermarking Undermines Uncertainty Quantification for LLMs**（[链接](http://arxiv.org/abs/2612.06243v1)）— 揭示合规水印与可靠性评估之间的结构性冲突，对部署侧有直接实践含义。
3. **Agentic Geometric Perception**（[链接](http://arxiv.org/abs/2612.06322v1)）— 以智能体自适应组合工具替代固定几何管线，代表 3D 感知的新问题设定，值得看其工具编排与中间结果利用方式。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*