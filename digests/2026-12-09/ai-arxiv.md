# ArXiv AI 研究日报 2026-12-09

> 数据来源: [ArXiv](https://arxiv.org/)（AI、机器学习、视觉、影像与定量生物）| 共 50 篇论文 | 生成时间: 2026-12-09 11:23 UTC

---

# ArXiv AI 研究日报（2026-12-09）

## 1. 今日速览

今日这批投稿中没有以散斑抑制或超声去噪为主线的核心论文，超声相关研究主要集中在**临床应用验证**和**成像前端设计**上：多模态大模型被首次系统用于光声图像质量评分，结果可与人评者相当；另有基于超声的大规模颈动脉斑块风险分层多中心研究，是今日少有的跨中心、回顾+前瞻临床证据。在“去噪/重建/质量评价”主线之外，值得关注的是**无参考评价与可测量性**的反思性工作（毒性评分不可复现），以及**流匹配噪声调度、按层 n-gram 嵌入、on-policy 蒸馏**等训练方法进展。整体看，今日更偏向“评价与稳健性”而非“新去噪架构”。

## 2. 重点论文

### 🩺 超声去噪、重建与质量评价（含相关医学影像）

**1. [Multimodal large language models can match human raters when comparing the quality of photoacoustic images](http://arxiv.org/abs/2612.13242v1)**
Gröhl, Cotrufo, Murugan et al.（cs.CV, eess.IV, physics.med-ph）
在 9 个光声数据集、436 张人工标注图像上基准测试 11 个多模态大模型，含单图评分与两图强制选择比较；这是今日最直接对应“图像质量评价”的工作，但对象是光声而非超声，需注意跨模态外推。

**2. [Artificial Intelligence-Based Carotid Plaque Risk Stratification in Ultrasound: A Large-Scale Multi-Center Retrospective and Prospective Study](http://arxiv.org/abs/2612.11078v1)**
Tang, Zhu, Chen et al.（cs.CV）
提出多视角深度学习模型（MVP）用超声图像做颈动脉斑块风险评估，并给出多中心回顾+前瞻证据；价值在于临床任务端到端验证与跨中心稳健性，而非去噪本身。

**3. [A Differentiable Polar Histogram Front End for Ultra-Lightweight Medical Image Classification](http://arxiv.org/abs/2612.12899v1)**
Karumarot（eess.IV, cs.CV, cs.LG）
把局部边缘/纹理/结构编码为可微极坐标直方图前端，减少从零学习的需求以压缩网络规模；属于“结构先验 + 端侧轻量”方向，可作超声去噪后特征前端与部署的延伸参考，但文中未见超声去噪验证。

**4. [Arbitrary Wave Compounding for 4D Transcranial Functional Ultrasound Imaging](http://arxiv.org/abs/2612.11589v1)**
Belgharbi, Jones-Sinnott, Santibanez et al.（physics.med-ph, eess.IV）
针对颅骨造成的收发灵敏度损失，提出任意波形复合替代默认平面波复合，用于 4D 经颅功能超声；与波束形成/发射策略直接相关，是今日最贴近“RF/通道与波束形成”主线的论文。

**5. [Object-Adaptive Scan Design for Sparse View CT Imaging](http://arxiv.org/abs/2612.13566v1)**
Lin, Rahman, Buzzard et al.（eess.IV）
提出 Expected View Covariance Loss 做扫描设计，面向工业 CT 稀疏视角重建；属重建/采样设计方向的通用成像方法，非超声，仅作方法借鉴。

**6. [AERIS-SLAM: Active-Emitter Robust Infrared Structural SLAM for Extreme Low-Light Scenes](http://arxiv.org/abs/2612.13533v1)**
Shankar, Yin, Ladosz（cs.RO, cs.CV）
处理主动红外投影仪投射的密集点图案对成像的干扰，思路与“主动发射器引起的结构化伪影鲁棒处理”相近；可作为结构化噪声/伪影抑制的跨模态参考，未见超声验证。

> 说明：今日 50 篇中未见专门的散斑抑制、自监督/无干净参考超声去噪，或超声专用无参考质量评价论文；因此本栏不补充未经验证的通用去噪方法。

### 🧠 大语言模型

**7. [Many Sites, Rich Gates: Scaling LLMs with Per-Layer N-gram Embeddings](http://arxiv.org/abs/2612.13575v1)**
Tarjan（cs.CL, cs.LG）
在每层加入可离线存放的 n-gram 嵌入结构，以突破加速器内存对参数量的限制；对“参数卸载/稀疏记忆”的架构设计有直接参考意义。

**8. [Recovery, Transfer and Forgetting with On-Policy Distillation](http://arxiv.org/abs/2612.13544v1)**
Adhikari, Strub, Hosking（cs.LG, cs.AI）
系统考察学生模型在 on-policy 蒸馏中究竟继承了什么：恢复、迁移与遗忘；对多专家合并与小模型后训练有实用价值。

**9. [The Mismeasure of Toxicity: Most Published Scores Cannot Be Identified, Reproduced, or Validated](http://arxiv.org/abs/2612.13623v1)**
Hartmann, Luther, Seiling et al.（cs.CL, cs.CY）
指出毒性评分依赖工具、版本与配置，多数已发表分数不可识别/复现/验证；是今日最有力的“评价可信度”警示，与质量评价方法论高度同构。

### 🤖 智能体与推理

**10. [OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents](http://arxiv.org/abs/2612.13675v1)**
Zhang, Tu, Wang et al.（cs.AI）
用有序状态变化预测替代重构式辅助目标，提高有限交互下的监督效率；面向基础模型智能体的 RL 训练。

**11. [Training Language Models to Orchestrate Their Own Exploration](http://arxiv.org/abs/2612.13552v1)**
Wu, Qu, Setlur et al.（cs.LG, cs.AI, cs.CL）
观察到 CoT 变长后大量算力花在反复细化已有方案上，转而训练模型自主编排探索；对测试时算力分配有启发。

**12. [Reference-Free Skill-Based Self-Evolution for Professional Work](http://arxiv.org/abs/2612.13587v1)**
Chen, Boppana, Song et al.（cs.AI, cs.CL, cs.LG）
去掉对外部验证器的依赖，让智能体在成功标准定性的专业任务上自我演化；直击真实场景无可靠判分器的痛点。

### 🔧 方法与框架

**13. [Noise Schedule Tuning for Flow Matching](http://arxiv.org/abs/2612.13634v1)**
Balcan, Boffi, Kalavas et al.（cs.LG, cs.AI）
针对流匹配中“把高斯变换为数据分布”的 ODE 过程研究噪声调度调优；是生成建模训练细节的系统性改进。

**14. [Blaze: Portable ML Compilation From Plain Loops for Humans and Agents](http://arxiv.org/abs/2612.13627v1)**
Singh（cs.PL, cs.AR, cs.DC）
让算子源码保持朴素循环，把内存层级、矩阵指令与线程同步交给编译器；对端侧与跨硬件部署的可移植性有现实意义。

**15. [TWMI-Bench: Benchmarking Active Visual Agents across Multiple Images](http://arxiv.org/abs/2612.13699v1)**
Liu, Luo, Chen et al.（cs.CV）
针对“Think-with-Images”范式，纠正现有评测局限于单张焦点图与固定小工具集的问题；多图主动视觉智能体的新基准。

### 📊 应用

**16. [Touch in the Loop: Hierarchical Visuo-Tactile World Action Models for Contact-Rich Manipulation](http://arxiv.org/abs/2612.13532v1)**
Liu, Gao, Zheng et al.（cs.RO, cs.CV）
发布 TouchAtlas：32,081 条视觉-触觉-语言-动作轨迹、105 个任务、26 种接触行为，覆盖成功/恢复/部分失败结果；接触密集型操作的重要数据与模型资源。

**17. [AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent](http://arxiv.org/abs/2612.13684v1)**
Li, Bian, Zhang et al.（cs.CL, cs.AI, cs.SD）
开源全双工语音交互智能体，同时释放数据、模型与在线 agent harness；工程可复用性高。

**18. [Heimdal: A PII Masking Model That Outperforms OpenAI's Privacy Filter and GLiNER2](http://arxiv.org/abs/2612.13614v1)**
Imam（cs.CL, cs.CR）
覆盖 25 种欧洲语言的 PII 掩码模型，在 REDACT 基准 13 种语言上残留 7.9% 个人数据字符；面向 LLM 前置隐私过滤的实用组件。

## 3. 研究趋势信号

今日投稿显示出两条并行信号。其一，**“评价本身”成为研究对象**：光声图像质量用多模态大模型对标人评、毒性评分被指不可复现、视觉智能体基准被指评测面过窄——评价的可识别性与可复现性正在被当作一等公民。其二，**训练与部署的效率工程化**：流匹配噪声调度、按层 n-gram 嵌入卸载、可移植 ML 编译、on-policy 蒸馏的继承机制，都指向“在有限内存与算力下榨取更多监督”。就你的超声主线而言，今日缺少散斑抑制与无参考评价的直接工作，但波束形成/发射策略（任意波形复合）与结构先验前端可作为下一步去噪与质量评价设计的输入。

## 4. 值得精读

1. **[Multimodal large language models can match human raters when comparing the quality of photoacoustic images](http://arxiv.org/abs/2612.13242v1)** — 与你关注的“质量评价”最贴近，且采用两图强制选择这一更接近人评习惯的范式；精读时重点关注它如何定义评分维度、如何处理训练数据稀缺模态，这些可直接迁移到超声无参考评价的设计。
2. **[Arbitrary Wave Compounding for 4D Transcranial Functional Ultrasound Imaging](http://arxiv.org/abs/2612.11589v1)** — 今日唯一直接触及超声发射/波束形成链路的论文，理解其复合策略有助于判断去噪应放在波束形成前（RF/通道域）还是图像域。
3. **[The Mismeasure of Toxicity](http://arxiv.org/abs/2612.13623v1)** — 虽非超声，但它对“分数依赖工具/版本/配置”的剖析，是构建可复现超声去噪与质量评价协议时最好的方法论警示。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*