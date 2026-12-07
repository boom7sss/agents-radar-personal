# 超声课题精读 · 2026-12-07

> 从近几年已发表的期刊和会议论文中择优，重点关注超声去噪、去散斑和去噪质评。

1. **A despeckling method for ultrasound images utilizing content-aware prior and attention-driven techniques.** · `Computers in biology and medicine · 2023`
   **做什么：** 内容感知先验+注意力去噪网络CAPAD，以保结构损失抑制纹理丢失；论文用超声图像数据评估去散斑与结构保真。
   **为什么读：** 可借鉴其保结构损失与先验引导嵌入优化模块的对照设计；但属早期工作，需核查是否仅合成噪声及有无无参考质评或医生评分。
   [阅读论文](https://doi.org/10.1016/j.compbiomed.2023.107515)

2. **Denoising of Medical Ultrasound Images Using Variational Autoencoders Guided by Attention Mechanisms.** · `Critical reviews in biomedical engineering · 2026`
   **做什么：** 大核注意力+CVAE生成式去散斑，在六个超声数据集上评估去噪与细节保留。
   **为什么读：** 可借鉴大核注意力扩大感受野以兼顾散斑抑制与结构；局限为未提供真实噪声建模、无参考指标或临床验证的具体证据。
   [阅读论文](https://doi.org/10.1615/critrevbiomedeng.2026060806)
