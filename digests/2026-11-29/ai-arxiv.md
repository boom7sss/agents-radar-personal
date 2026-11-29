# ArXiv AI 研究日报 2026-11-29

> 数据来源: [ArXiv](https://arxiv.org/)（AI、机器学习、视觉、影像与定量生物）| 共 50 篇论文 | 生成时间: 2026-11-29 18:43 UTC

---

# ArXiv AI 研究日报（2026-11-29）

## 1. 今日速览

今日超声方向呈现明显的“物理建模 + 任务验证”转向：扩散模型开始用结构化噪声替代像素独立高斯噪声以刻画声学雾状伪影，Gaussian Splatting 与通道校准分别从传播物理和 RF/通道域切入重建，伪标签加权则直面跨设备域适应。值得注意的是，多数超声工作把结构保真与下游临床任务作为评价锚点，而非仅报告平滑度或 PSNR/SSIM。同日多篇工作（TAT-Det、BioScore、BOP-Refer）强调数据集与基准的“验证缺口”，说明社区正从模型堆叠转向可检验的证据链。泛 AI 侧的信号是面向效率与可控性的结构性改造：循环 Transformer 的稀疏化、流式视频 VAE 的因果窗口注意力、以及针对编码智能体“过度编辑”的归因分析。

> 说明：本期 50 篇中，明确针对超声去噪（散斑抑制）、无干净参考去噪、无参考质量评价的论文实际数量有限；以下仅按原文可支撑的内容归类，未将通用方法表述为已获超声验证。

---

## 2. 重点论文

### 🩺 超声去噪、重建与质量评价（当前重点）

**1. Structured Noise Diffusion for Echocardiography Haze Removal**
[arXiv:2611.33860](http://arxiv.org/abs/2611.33860v1)
Z. Luo, H. Li, M. Wang 等 | cs.CV
核心贡献：针对超声心动图中空间结构化的雾状伪影，用结构化噪声替代常规扩散模型的像素独立高斯噪声，以更好表征局部超声雾。值得关注：直接命中“散斑/雾状伪影建模”这一去噪核心难点，但摘要未给出定量结果，需读正文确认结构保真证据。

**2. CROSS-Calib: Selective Channel Calibration for Ultrasound Reconstruction**
[arXiv:2611.31684](http://arxiv.org/abs/2611.31684v1)
T. Hu, J. Zhou | cs.AI
核心贡献：提出选择性通道校准，在保留有效回波的前提下纠正通道误差、去除瞬态干扰。值得关注：属通道/RF 域的前置处理，与波束形成链路直接相关，是“通道数据 + 重建”方向的少数代表。

**3. XFreq: Geometry-Aligned Cross-View Residual Learning for Sparse 3D Ultrasound Reconstruction**
[arXiv:2611.30869](http://arxiv.org/abs/2611.30869v1)
Y. Lu, P. E. Grant, D. Karimi | cs.CV
核心贡献：面向稀疏 2D 切片重建 3D 体数据，用几何对齐的跨视图残差学习处理大量未观测体素。值得关注：问题定义清晰（采集位姿已知但覆盖稀疏），与常规插值方法形成对照。

**4. UPP-Gauss: Ultrasound Propagation Physics-informed Gaussian Splatting for B-mode Novel-View Synthesis**
[arXiv:2611.33920](http://arxiv.org/abs/2611.33920v1)
G. Jung, S.-H. Oh, M.-G. Kim 等 | cs.CV
核心贡献：把声波在组织中的传播与探头位姿相关的成像变化显式纳入 Gaussian Splatting，用于 B 模式新视图合成。值得关注：物理先验而非纯外观拟合，是“传播模型 + 重建”的可读样本。

**5. Continuous Foundation-Guided Pseudo-Label Weighting for Breast Ultrasound Domain Adaptation**
[arXiv:2611.33843](http://arxiv.org/abs/2611.33843v1)
X. Fan, X. Li | cs.CV
核心贡献：用连续的基础模型引导权重为 EMA 教师生成的伪标签加权，做无监督域适应下的乳腺超声分割。值得关注：直接对标“跨扫描仪/跨机构泛化差”这一跨设备稳健性问题；摘要未报告具体跨域增益。

**6. Frame geometry, fascicle extrapolation and leaderboard overfitting in muscle ultrasound**
[arXiv:2611.33539](http://arxiv.org/abs/2611.33539v1)
S. Kooklan | cs.CV, eess.IV
核心贡献：系统测量存储帧几何、筋膜外推方式与公共 leaderboard 调参对羽状角、肌束长度、肌厚自动读数的影响。值得关注：罕见的“评价方法学”论文，直指超声测量中的隐性偏差来源，对质量评价设计有直接借鉴价值。

**7. TAT-Det: A Dataset for Testicular Appendage Torsion Detection and Segmentation in Ultrasound Images**
[arXiv:2611.33940](http://arxiv.org/abs/2611.33940v1)
Y. Jiang, J. Jiang, L. Fan 等 | cs.CV
核心贡献：构建儿童急性阴囊急症中睾丸附件扭转的检测与分割数据集。值得关注：填补标准化数据缺口，属临床任务证据型工作；摘要未披露规模与性能数字。

**8. HuluOPD: Unifying Heterogeneous Medical Specialists into One Lightweight Model with Unlabeled Prompts**
[arXiv:2611.32021](http://arxiv.org/abs/2611.32021v1)
Y. Zhang, S. Jiang, Y. Tang 等 | cs.CV, cs.AI, cs.CL
核心贡献：用无标注提示把架构各异、数据私有的专科医学 VLM 蒸馏统一为单一轻量模型。值得关注：与端侧/低成本部署诉求相关，但属通用医学多模态，非超声专有成果。

**9. ReCAP: Sequential Concept Acquisition with Guarantees under Imperfect Concept Predictors**
[arXiv:2611.31776](http://arxiv.org/abs/2611.31776v1)
M. Nahiduzzaman, S. Korevaar, A. Bab-Hadiashar 等 | cs.CV
核心贡献：在概念预测器不完美时，为序贯概念获取提供理论保证，避免正确诊断建立在错误概念之上。值得关注：可解释诊断的可信度问题，对超声等“基于征象判读”的场景有方法迁移潜力（原文未做超声验证）。

> 本类未纳入其它论文：50 篇中无专门讨论散斑抑制或无参考质量评价指标（如 NR-IQA 用于超声）的独立工作，故不凑数。

---

### 🧠 大语言模型（架构、训练、对齐、评估）

**10. Mixture-of-Loops Transformer**
[arXiv:2611.34923](http://arxiv.org/abs/2611.34923v1)
L. Zhu, S. Wang, X. Yang 等 | cs.LG, cs.CL
核心贡献：重新设计循环 Transformer 中相邻循环间的信息传递机制，以稀疏混合方式推进表达力–效率前沿。值得关注：架构层面的实质改造，而非参数缩放。

**11. Diverse Alternative Reasoning Traces for Hard Math Problems**
[arXiv:2611.34928](http://arxiv.org/abs/2611.34928v1)
L. Aichberger, A. Golinski, A. Blaas 等 | cs.CL, cs.AI, cs.LG
核心贡献：针对难题在独立蒙特卡洛采样下正确轨迹稀少的问题，提出多样化的替代推理轨迹用于后训练。值得关注：直击数学推理后训练的数据瓶颈。

**12. Tokenisation is not in APX**
[arXiv:2611.34938](http://arxiv.org/abs/2611.34938v1)
V. Kastreva, P. Whittington, D. Komm 等 | cs.CL, cs.LG
核心贡献：证明除非 P=NP，否则不存在多项式时间算法能得到常数因子内的最优分词器，即分词问题不在 APX 类。值得关注：为分词器设计的经验取舍提供了复杂度层面的下界依据。

---

### 🤖 智能体与推理（规划、工具使用、多智能体、思维链）

**13. DRBench Pro: A Knowledge-Centric Benchmark for Professional Deep Research Agents**
[arXiv:2611.34852](http://arxiv.org/abs/2611.34852v1)
H. Huang, Y. Yan, X. Wu 等 | cs.CL, cs.AI
核心贡献：提出以知识为中心的深度研究智能体基准，评估报告覆盖了哪些研究方向及其深度，而非仅评报告质量。值得关注：弥补现有基准在“覆盖面/深度”维度上的空白。

**14. Attack Policy Selection can Mislead Monitor Evaluators**
[arXiv:2611.34934](http://arxiv.org/abs/2611.34934v1)
C. Griffin, O. Makins, A. Cooper Stickland 等 | cs.LG, cs.AI
核心贡献：以一款已下线生产环境的 OpenAI 监控器为案例，发现其测得假阴性率会受攻击策略选择影响而被误导。值得关注：对 AI 监控评估方法本身的有效性提出警示，属对齐评估的方法论问题。

**15. Cairn: Object-Centric 3D Trajectory Priors for Steering Frozen VLAs**
[arXiv:2611.34914](http://arxiv.org/abs/2611.34914v1)
A. Kratimenos, K. Daniilidis, E. Chatzipantazis | cs.RO, cs.CV
核心贡献：用物体中心的 3D 轨迹先验引导冻结的视觉–语言–动作模型，缓解其对训练布局的依赖。值得关注：无需为每个新布局采集机器人数据的思路，具工程价值。

---

### 🔧 方法与框架（新技术、基准、效率优化）

**16. LiveVAE: Causal Window Attention Makes Efficient Streaming Video VAE**
[arXiv:2611.34912](http://arxiv.org/abs/2611.34912v1)
J. An, S. Zhao, L. Li 等 | cs.CV
核心贡献：用因果窗口注意力替代重卷积/全帧注意力，降低流式视频 VAE 的延迟瓶颈。值得关注：视频 VAE 是交互式生成与编辑管线的主要时延来源，此为直指瓶颈的效率工作。

**17. ProbFaS: Probabilistic Video Frame Selection for MLLMs via Multi-Fidelity Calibration**
[arXiv:2611.34903](http://arxiv.org/abs/2611.34903v1)
T. Zhang, M. Nautiyal, H. Eidmann 等 | cs.CV
核心贡献：用多保真度校准的概率化选帧，替代均匀采样与现有免训练选择器。值得关注：长视频 MLLM 成本控制的关键环节。

**18. How Much Do Coding Agents Over-Edit, and Why?**
[arXiv:2611.34875](http://arxiv.org/abs/2611.34875v1)
A. Goel, B. Steenhoek, Y. Hu | cs.SE, cs.AI
核心贡献：提出 Delta Residue Attribution，通过回放智能体轨迹追踪每个补丁块，区分“多余编辑”与“必要编辑”。值得关注：把“补丁更大即过度编辑”的直觉转化为可归因的实证问题。

---

### 📊 应用（垂直领域、多模态、代码生成）

**19. A gene informed benchmark for BioScoring of pathology foundation models**
[arXiv:2611.34930](http://arxiv.org/abs/2611.34930v1)
P. Vilars, V. Q.-H. Trinh, M. Vakalopoulou 等 | cs.LG
核心贡献：提出 BioScore，量化病理基础模型所表征的生物学信息，而非仅看分类/检索表现。值得关注：与本期“从性能指标转向证据链”的主线一致。原文未涉及超声。

**20. A Survey of Security, Privacy, and Ethics of Large Language Models in Telecom**
[arXiv:2611.34868](http://arxiv.org/abs/2611.34868v1)
J. Bose, S. Adyapak | cs.CR, cs.AI, cs.CY
核心贡献：梳理 LLM 在电信客服、网络分析与运维中的隐私、安全与伦理风险。值得关注：垂直行业落地的合规视角综述。

---

## 3. 研究趋势信号

三个信号较清晰。其一，超声方向正从“外观拟合”转向“物理与链路建模”：结构化噪声、传播物理、通道校准分别对应图像域、波前域与 RF 域，评价也更多锚定解剖边界与临床任务。其二，评价方法学开始自我审视——从 leaderboard 过拟合、概念预测器不完美下的保证，到监控器假阴性率被策略选择误导、病理模型的生物学表征，共同指向“指标本身是否可信”。其三，效率改造趋向结构性：因果窗口注意力、循环稀疏化、概率化选帧，都是在既有范式内做机制级替换，而非继续扩大规模。

---

## 4. 值得精读

- **Frame geometry, fascicle extrapolation and leaderboard overfitting in muscle ultrasound**（[2611.33539](http://arxiv.org/abs/2611.33539v1)）：若你的目标是超声去噪后的质量评价，这篇提供了少见的“测量偏差从何而来”的实证框架，其结论可直接迁移到去噪评估的协议设计中，避免把指标偏差误读为模型优劣。

- **Structured Noise Diffusion for Echocardiography Haze Removal**（[2611.33860](http://arxiv.org/abs/2611.33860v1)）：与“散斑/雾状伪影的结构化建模”这一核心问题最贴近，噪声先验的设计细节值得逐段核对，并重点检查其是否报告了解剖边界保持类证据而非仅整体平滑度。

- **How Much Do Coding Agents Over-Edit, and Why?**（[2611.34875](http://arxiv.org/abs/2611.34875v1)）：Delta Residue Attribution 的“回放 + 块级归因”思路，同样适用于超声去噪中“哪些改动是必要结构恢复、哪些是多余平滑”的归因问题，方法论价值可能超过其原领域。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*