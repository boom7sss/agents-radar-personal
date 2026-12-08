# ArXiv AI 研究日报 2026-12-08

> 数据来源: [ArXiv](https://arxiv.org/)（AI、机器学习、视觉、影像与定量生物）| 共 50 篇论文 | 生成时间: 2026-12-08 10:56 UTC

---

# ArXiv AI 研究日报（2026-12-08）

## 1. 今日速览

今日投稿中直接面向超声去噪、重建与质量评价的论文数量有限，且集中在临床应用侧：颈动脉斑块风险分层、微超声前列腺癌检测、造影超声视频诊断推理，以及一项提示“强度校正预处理可能成为肿瘤图像隐性空间混杂源”的方法学工作。值得注意的是，今日没有出现针对散斑抑制、RF/IQ/通道数据波束形成或无参考超声质量评价的专门论文，相关方向本期只能作为空白信号记录，不宜用通用去噪方法充数。其余投稿以视觉生成、3D/4D 重建、智能体与 LLM 评估为主，部分可迁移至超声重建管线（如 4D 高斯重建、测试时缩放策略、修正/编解码效率）。

## 2. 重点论文

### 🩺 超声去噪、重建与质量评价（本期直接相关论文较少）

**1. Artificial Intelligence-Based Carotid Plaque Risk Stratification in Ultrasound: A Large-Scale Multi-Center Retrospective and Prospective Study**
http://arxiv.org/abs/2612.11078v1
T. Tang, Z. Zhu, J. Chen 等
提出多视角深度学习模型（MVP）用于超声颈动脉斑块风险评估，覆盖多中心回顾与前瞻研究，是本期超声方向证据等级最高的临床任务工作；摘要未披露具体量化指标，需读原文核实。

**2. ProstCam: Interpretable Prostate Cancer Detection in Micro-Ultrasound under Weak Concept Supervision**
http://arxiv.org/abs/2612.10694v1
O. Dzikunu, M. Harmanani, Z. Guo 等
面向微超声（muUS）的可解释前列腺癌检测，以弱概念监督替代对 PRI-MUS 主观评分的依赖；与“结构保真/可解释性”诉求一致，但摘要未给出性能数据。

**3. Protecting Tumour Signal from Intensity Correction Preprocessing in MRI and Ultrasound: Theory of Hidden Spatial Confounding, Evidence and Practical Rules**
http://arxiv.org/abs/2612.10047v1
A. Abed
指出强度校正在肿瘤图像中会引入隐性空间混杂，并提出实用规则；这是本期最贴近“去噪/预处理不得损伤结构”原则的方法学论文，对超声与 MRI 均适用，值得作为管线设计约束阅读。

**4. PGR-CEUS: Phase-Grounded Reasoning for Contrast-Enhanced Ultrasound Video Diagnosis**
http://arxiv.org/abs/2612.09802v1
J. Liu, X. Du, Y. Ru 等
针对造影超声长视频中诊断证据集中于少数时相的问题，提出相位锚定的推理框架，替代无内容感知的均匀采样；属于超声视频理解与证据定位，不是去噪工作。

> 说明：本日 50 篇中未检索到散斑抑制、自监督/无干净参考超声去噪、RF/IQ/通道数据与波束形成、无参考超声质量评价的专门论文。相关信息仅在下方“研究趋势信号”中作为缺口记录，不将通用视觉方法表述为已验证的超声成果。

### 🧠 大语言模型（架构、训练、对齐、评估）

**5. Imitation Imports a Teacher's Mistakes; Selection Entrenches the Student's Own**
http://arxiv.org/abs/2612.11691v1
L. Yue, L. Chen, A. Velasquez 等
以教师模型的自然错误作为“可追踪标记”，追踪蒸馏、选择等后训练路径中错误的来源与固化机制，为后训练数据筛选提供诊断视角。

**6. SindhiLLM: Continued Pretraining, Supervised Fine-Tuning, and Vocabulary Compatibility in Adapting TinyLlama to Sindhi**
http://arxiv.org/abs/2612.11651v1
M. A. Jamali, D. Mahdi
在 391 万行文本上继续预训练、15.5 万条指令上 SFT，并重建 42,681 词表将 TinyLlama-1.1B 适配信德语；对低资源语言适配与词表兼容性问题有直接参考价值。

**7. Many Benign Errors are Better than A Few Severe Ones: Evaluating Hallucination Severity**
http://arxiv.org/abs/2612.11636v1
S. Ramprasad, P. Mani, C. Tan 等
主张将摘要幻觉从二元判定改为严重度评估，区分推断性内容与严重失实，对事实性评测设计有方法学意义。

**8. The Trace of a Lucky Answer: Measuring Confidence on Chain-Following Tasks**
http://arxiv.org/abs/2612.11641v1
L. Hu, Y. Tang
研究当决定答案的事实被替换时答案不变的“侥幸正确”现象，检验置信度门控能否识别此类情况，直接关系推理时算力分配。

**9. What Learned KV-Cache Compensation Actually Repairs**
http://arxiv.org/abs/2612.11620v1
S. Rai
系统检验 KV 缓存压缩中“学习式补偿”究竟修复了什么：免训练补偿收益有限，学习式补偿仅在特定条件下有效；对长上下文推理的显存优化有警示意义。

### 🤖 智能体与推理（规划、工具使用、多智能体）

**10. Action Decision Models for Computer Use**
http://arxiv.org/abs/2612.11711v1
Z. Ma, P. Teterwak, D. An 等
提出动作决策模型（ADM），用教师的前瞻比较学习可复用的动作偏好，同时服务于测试时缩放与执行器改进，针对“动作看似合理但无进展”的问题。

**11. When Knowledge Goes Stale: Evaluating and Repairing Externalized Knowledge in GUI Agents under Environment Drift**
http://arxiv.org/abs/2612.11614v1
J. An, S. Im, S. Hwang
发布 WebArena-Drift 诊断基准，在保持任务可解的前提下改变 UI 与流程，评估并修复记忆增强网页智能体的陈旧知识问题。

**12. HIVE: Graph-Valued Probabilistic Latent Memory for Cooperative Multi-Agent Language Models**
http://arxiv.org/abs/2612.11675v1
O. Haq
以图值概率隐记忆替代“解码—再编码”的语言通信，探索通过组织与协调而非单模型容量扩展智能。

**13. Customizing Agents from Past Trajectories: An Interaction Design Space and Self-Grounded Probe**
http://arxiv.org/abs/2612.11660v1
N. Tang, R. Cheng, A. Ross 等
研究从历史会话轨迹生成 AGENTS.md 规则与技能的交互设计空间，指出技术管线之外的用户侧设计仍欠缺考察。

### 🔧 方法与框架（新技术、基准、效率优化）

**14. PointSplatV2: Query-Based Feed-Forward 4D Gaussian Reconstruction**
http://arxiv.org/abs/2612.11717v1
Y. Guo, L. Qiu, Y. Yang 等
面向实时空间计算的即席动态重建，以查询式前馈预测 4D 高斯表示，改善自由视角下的渲染稳定性；其“逐输入对齐”缺陷的修复思路对动态重建管线有迁移价值。

**15. How Should We Scale Visual Generation at Test Time? Depth, Breadth, and Hybrid Strategies**
http://arxiv.org/abs/2612.11710v1
S. Jaiswal, M. Prabhudesai, N. Bhardwaj 等
系统比较测试时缩放的深度、宽度与混合策略在准确率、延迟、吞吐、算力与视觉质量上的权衡，是生成侧算力分配的实用基准。

**16. Fantastic Tokens and Where to Edit Them: Fast, Faithful Editing with Sparse Edit Maps**
http://arxiv.org/abs/2612.11698v1
C.-H. Lin, J. Huang, H. Li 等
发现局部编辑仅涉及少量隐 token，只回填这些 token 即可保持未编辑内容不漂移，显著降低编辑成本；对“局部修改不损伤全局”的保真思路有借鉴意义。

### 📊 应用（垂直领域、多模态、代码生成）

**17. MedNav: Navigating Guideline Graphs for Evidence-Grounded Surgical Procedure Coding**
http://arxiv.org/abs/2612.11687v1
A. Aghdam, S. Bonk, M. Alizadeh
将 LLM 锚定到指南图谱上生成 CPT 手术编码，要求每个编码有文档事实支撑并遵守逐年变化的计费规则，是“证据落地 + 规则约束”的垂直应用范例。

**18. Towards Standardizing H&E Biomarkers with AI: A Pan-Cancer Validation of Prognostic Value in TCGA with HETA**
http://arxiv.org/abs/2612.11642v1
A. Möllers, M. Sextro, C. Böhm 等
基于病理基础模型在 TCGA 上做泛癌种预后价值验证，推进 H&E 组织形态学生物标志物的标准化。

**19. BrainGraphFormer: Anatomy-Aware Image-to-Graph Prediction of Brain Connectivity from T1-weighted MRI**
http://arxiv.org/abs/2612.11648v1
A. Aghdam, N. Mouchtouris, K. Hines 等
从 T1 加权 MRI 预测结构连接组图，规避 dMRI 纤维追踪的采集限制，属医学影像到图结构的跨模态预测。

**20. Code Any Shape: Feedforward 3D Program Generation from a Single Image**
http://arxiv.org/abs/2612.11712v1
Z. Zheng, W. Cao, C. Wang 等
将 3D 形状表示为可编辑的参数化程序并自回归生成，替代难以编辑的网格表示，服务结构化 3D 内容生产。

## 3. 研究趋势信号

今日投稿呈现两条清晰信号。其一是**“预处理即混杂源”的方法学反思**：强度校正损伤肿瘤信号的理论分析，与超声临床模型对可解释性、证据定位的强调相互呼应，说明医学影像社区正从“观感/平均指标”转向结构保真与因果可辨。其二是**推理算力的精细分配**：置信度门控、测试时缩放策略比较、KV 缓存补偿审计、稀疏编辑 token 回填，共同关心“把算力花在何处”。相较之下，超声基础问题（散斑抑制、RF/IQ 域处理、无参考质量评价、跨设备稳健性）在本期明显缺席，构成值得跟踪的空白而非结论。

## 4. 值得精读

**1. Protecting Tumour Signal from Intensity Correction Preprocessing in MRI and Ultrasound: Theory of Hidden Spatial Confounding, Evidence and Practical Rules**
http://arxiv.org/abs/2612.10047v1
直接触及“去噪/校正是否损伤病灶”的核心矛盾，给出理论、证据与可操作规则，且明确覆盖超声，是本期与你的研究重点最契合的方法学论文。

**2. Artificial Intelligence-Based Carotid Plaque Risk Stratification in Ultrasound: A Large-Scale Multi-Center Retrospective and Prospective Study**
http://arxiv.org/abs/2612.11078v1
多中心回顾加前瞻设计在超声 AI 中较为少见，可作为评估“临床任务证据强度”的参照；建议重点核对其评价指标与跨中心稳健性设置。

**3. PointSplatV2: Query-Based Feed-Forward 4D Gaussian Reconstruction**
http://arxiv.org/abs/2612.11717v1
虽非超声工作，但其“查询式前馈 + 自由视角稳定渲染”的重建范式，对动态超声序列的实时重建与结构一致性评估有潜在迁移价值；阅读时需注意其验证域为通用 4D 场景，不能直接等同于超声验证。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*