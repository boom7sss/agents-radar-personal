# ArXiv AI 研究日报 2026-11-28

> 数据来源: [ArXiv](https://arxiv.org/)（AI、机器学习、视觉、影像与定量生物）| 共 50 篇论文 | 生成时间: 2026-11-28 18:15 UTC

---

# ArXiv AI 研究日报（2026-11-28）

## 1. 今日速览

今日投稿在超声方向上明显聚焦于“物理先验 + 去噪与重建一体化”：UPP-Gauss 用声学传播物理约束高斯泼溅做 B 模式新视角合成，CROSS-Calib 直接处理通道数据，两者都在去噪的同时追求结构保真；XFreq、Frame geometry 则揭示稀疏切片重建与测量工具本身带来的系统性偏差，提示“去噪后质量评价”不能只看平滑度。跨设备稳健性方面，HuluOPD 提出无需标注提示即可统一异构专科模型的思路，CLASP 用视觉语言模型做零样本 OOD 检测，可作为超声跨机构泛化的延伸参考。通用 AI 侧，Mixture-of-Loops Transformer、Tokenisation 不可近似性证明与多用户语音智能体基准 $\mu$-Bench 值得关注，但均未在超声上验证，不应当作超声成果解读。

## 2. 重点论文

### 🩺 超声去噪、重建与质量评价

- **[UPP-Gauss: Ultrasound Propagation Physics-informed Gaussian Splatting for B-mode Novel-View Synthesis](http://arxiv.org/abs/2611.33920v1)**
  Guil Jung, Seok-Hwan Oh, Myeong-Gee Kim 等
  把组织内声学传播与探头位姿变化引起的外观变化显式建模进高斯泼溅，目标不是平滑观感而是位姿一致的 B 模式合成，是“物理约束 + 去噪/合成一体”的代表性路线。

- **[CROSS-Calib: Selective Channel Calibration for Ultrasound Reconstruction](http://arxiv.org/abs/2611.31684v1)**
  Tongxiao Hu, Junyu Zhou
  直接在通道数据层面做选择性校准，目标是在去除瞬态干扰的同时保留有效回波——正对应“RF/IQ/通道数据与波束形成”这一重点，值得看其如何定义“有效回波”的保真指标。

- **[XFreq: Geometry-Aligned Cross-View Residual Learning for Sparse 3D Ultrasound Reconstruction](http://arxiv.org/abs/2611.30869v1)**
  Yuhuan Lu, P. Ellen Grant, Davood Karimi
  针对稀疏 2D 切片留下大量未观测体素的问题，用几何对齐的跨视角残差学习替代插值，是稀疏重建中结构保真思路的代表。

- **[Structured Noise Diffusion for Echocardiography Haze Removal](http://arxiv.org/abs/2611.33860v1)**
  Zike Luo, Hao Li, Mengxiao Wang 等
  指出常规扩散模型的像素独立高斯噪声无法表达局部化的超声雾状伪影，改用结构化噪声建模——这是散斑/雾状退化去除中“噪声先验是否匹配成像物理”的关键问题。

- **[Frame geometry, fascicle extrapolation and leaderboard overfitting in muscle ultrasound](http://arxiv.org/abs/2611.33539v1)**
  Soheil Kooklan
  系统测量帧几何、筋膜外推方式与在小规模公开排行榜上调参三类因素对羽状角、肌束长度与肌厚读数的影响，直接指向“去噪/测量流程本身引入的偏差”，是质量评价环节最值得警惕的一篇。

- **[Continuous Foundation-Guided Pseudo-Label Weighting for Breast Ultrasound Domain Adaptation](http://arxiv.org/abs/2611.33843v1)**
  Xinyu Fan, Xinyi Li
  用 EMA 教师生成目标域伪标签并以基础模型连续加权，直接针对跨扫描仪、跨机构泛化，是跨设备稳健性方面的超声实证工作。

- **[HuluOPD: Unifying Heterogeneous Medical Specialists into One Lightweight Model with Unlabeled Prompts](http://arxiv.org/abs/2611.32021v1)**
  Yuncheng Zhang, Songtao Jiang, Yitian Tang 等
  在专科数据私有、架构不统一的前提下把多个专科 VLM 蒸馏为一个轻量模型，对端侧部署与跨机构模型整合有参考价值（属医学影像延伸，非超声专用）。

- **[CLASP: Complementary Layer Selection and Profiling for Zero-Shot OOD Detection using Vision-Language Models](http://arxiv.org/abs/2611.28986v1)**
  Saahil Islam, Adarsh Bhandary Panambur, Teodora Spasojevic 等
  指出依赖末层置信度或熵选层会丢失互补信息，改为互补层选择与画像，为跨设备/跨中心的分布漂移检测提供无监督工具（医学影像延伸）。

- **[TAT-Det: A Dataset for Testicular Appendage Torsion Detection and Segmentation in Ultrasound Images](http://arxiv.org/abs/2611.33940v1)**
  Ying Jiang, Juntao Jiang, Linxuan Fan 等
  针对小儿急性阴囊急症缺乏标准化数据集的问题构建检测与分割基准，为超声下游临床任务提供真实标注证据来源。

### 🧠 大语言模型

- **[Mixture-of-Loops Transformer](http://arxiv.org/abs/2611.34923v1)**
  Lianghui Zhu, Shijie Wang, Xinggang Hu 等
  重新设计循环 Transformer 中相邻循环间的传递机制，试图在复用共享层的表达力与效率之间推进前沿。

- **[Tokenisation is not in APX](http://arxiv.org/abs/2611.34938v1)**
  Violeta Kastreva, Philip Whittington, Dennis Komm 等
  证明除非 P=NP，否则不存在多项式时间算法能把分词目标逼近到最优的任意常数倍，对直接与自底向上分词在压缩/非压缩目标下均成立。

- **[Diverse Alternative Reasoning Traces for Hard Math Problems](http://arxiv.org/abs/2611.34928v1)**
  Lukas Aichberger, Adam Golinski, Arno Blaas 等
  针对难题在独立蒙特卡洛采样下难以获得通过验证器的轨迹，提出多样化替代推理轨迹的后训练策略。

### 🤖 智能体与推理

- **[DRBench Pro: A Knowledge-Centric Benchmark for Professional Deep Research Agents](http://arxiv.org/abs/2611.34852v1)**
  Han Huang, Yuchen Yan, Xingyu Wu 等
  现有基准评报告质量但缺少“覆盖了哪些研究方向、深度如何”的知识中心评估，该基准补上这一维度。

- **[Tracking Any Point with Agentic Visual Reasoning](http://arxiv.org/abs/2611.34943v1)**
  Xuweiyi Chen, Jin Yao, Linzhan Mou 等
  指出点对应要求像素级定位、超出 VLM 擅长的物体级识别，用智能体式视觉推理来补这一能力缺口。

- **[$\mu$-Bench: Benchmarking Multi-User Task Completion in Shared Interaction Voice Agents](http://arxiv.org/abs/2611.34920v1)**
  Qihao Lin, Guanxu Chen, Shuhang Zheng 等
  面向共享空间中多用户相互依赖请求、逐用户权限与隐私约束的联合任务完成评测，填补会话中参与者实时反应的覆盖空白。

- **[Attack Policy Selection can Mislead Monitor Evaluators](http://arxiv.org/abs/2611.34934v1)**
  Charlie Griffin, Oliver Makins, Asa Cooper Stickland 等
  以某生产环境 OpenAI 监控器为案例，发现用攻击策略生成的转录评估监控器会系统性误导测得的漏报率，对智能体安全评估方法本身提出质疑。

### 🔧 方法与框架

- **[A gene informed benchmark for BioScoring of pathology foundation models](http://arxiv.org/abs/2611.34930v1)**
  Paul Vilars, Vincent Quoc-Huy Trinh, Maria Vakalopoulou 等
  提出 BioScore，用量化模型表征生物学信息的方式评估病理基础模型，而非只看下游分类/检索性能。

- **[Improving and Expanding Video Editing Capabilities Without Videos](http://arxiv.org/abs/2611.34941v1)**
  Ji Xie, Yanhao Jia, Xiangpeng Yang 等
  尝试在没有成对源/编辑视频的情况下把图像编辑能力迁移到视频编辑器，绕开配对数据瓶颈。

- **[LiveVAE: Causal Window Attention Makes Efficient Streaming Video VAE](http://arxiv.org/abs/2611.34912v1)**
  Jiachen An, Sijie Zhao, Le Li 等
  指出视频 VAE 是交互式生成/编辑流水线的主要延迟瓶颈，用因果窗口注意力替代重卷积或全帧注意力。

- **[Interpretable and Accurate Hybrid Decision Trees with Selective Case-Based Splits](http://arxiv.org/abs/2611.34887v1)**
  Cristiano Landi, Alessio Cascione, Riccardo Guidotti
  在贪心学习框架内引入选择性案例式分裂，兼顾决策树的可解释性与预测性能。

### 📊 应用

- **[How Much Do Coding Agents Over-Edit, and Why? An Empirical Study of Unneeded Edits in Repository-Level Agent Patches](http://arxiv.org/abs/2611.34875v1)**
  Aakash Goel, Benjamin Steenhoek, Yu Hu
  提出 Delta Residue Attribution，回放智能体轨迹并逐块追踪补丁，回答“补丁大是否等于过度编辑、多出的编辑从哪来”。

- **[Enhancing Maritime Domain Awareness using Latent Space Representations](http://arxiv.org/abs/2611.34899v1)**
  Rikard Vinge, Miguel A. Belenguer-Plomer, Isabelle Wittmann 等
  基于地理空间基础模型 TerraMind，直接在压缩潜空间而非原始 Sentinel-1 影像上做海事态势感知。

- **[Towards Closing the Performance Gap in Cross-Modal Place Recognition](http://arxiv.org/abs/2611.34877v1)**
  Ofer Idan, Dan Badur, Yoli Shavit
  用自然语言描述匹配带地理标签的参考图像库，指出现有视觉语言模型在该任务上仍显著落后于视觉位置识别。

- **[Shape-Aware Three-Way Merge for RDF Knowledge Graphs](http://arxiv.org/abs/2611.34870v1)**
  Steve Brown
  由 SHACL 形状界定基数、从而界定何谓冲突，用集合代数合并规范三元组，给出实现与评估。

## 3. 研究趋势信号

今日超声投稿的共同信号是“把成像物理写进模型”：声学传播（UPP-Gauss）、通道级校准（CROSS-Calib）、几何对齐残差（XFreq）都在去噪的同时约束结构，而非单纯比较平滑度。与之呼应，Frame geometry 一文提醒测量与评测流程本身会引入偏差，说明去噪后的无参考质量评价正从“观感指标”转向“任务与几何一致性”。跨设备方向则以域自适应伪标签加权与零样本 OOD 检测为代表。需强调，通用侧的循环 Transformer、分词不可近似性与视频 VAE 效率工作均未在超声上验证。

## 4. 值得精读

1. **[UPP-Gauss](http://arxiv.org/abs/2611.33920v1)** — 在超声去噪与合成中显式引入声学传播物理，是判断“物理先验能否替代纯数据驱动去噪”的关键样本，且直接关系到结构保真如何被定义与检验。
2. **[Frame geometry, fascicle extrapolation and leaderboard overfitting in muscle ultrasound](http://arxiv.org/abs/2611.33539v1)** — 把帧几何、外推方式与排行榜调参三类偏差量化，对任何做超声测量或质量评价的流程都是方法学警示，适合作为评测设计的对照阅读。
3. **[CROSS-Calib](http://arxiv.org/abs/2611.31684v1)** — 直接在通道数据层面处理干扰并强调保留有效回波，是“RF/IQ/通道与波束形成”这一重点下最贴题的工程路线，可与 UPP-Gauss 的物理建模对照。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*