# 超声课题精读 · 2026-11-30

> 从近几年已发表的期刊和会议论文中择优，重点关注超声去噪、去散斑和去噪质评。

1. **Hybrid Physics-Driven Deep Learning for Enhanced Ultrasound Image Quality and Speckle Noise Suppression.** · `Ultrasonic imaging · 2026`
   **做什么：** 提出物理正则化自监督去噪U-Net（PR-SSD-Net），以乘性散斑统计约束残差噪声模式，在保留结构的同时抑制散斑。
   **为什么读：** 可迁移点是把物理散斑统计作为残差一致性损失，用于自监督训练无需干净标签；前提是噪声模型须与真实采集或体模散斑匹配。
   [阅读论文](https://doi.org/10.1177/01617346261452679)

2. **A Novel Preprocessing Method for Common Carotid Artery Ultrasound Images Based on Phase Asymmetry Metric and Non-subsampled Shearlet Transform.** · `Ultrasonic imaging · 2026`
   **做什么：** 用非下采样剪切波域分频子带、对高频子带自适应阈值去散斑，再用相位不对称度量做边缘增强，在模拟颈动脉图像评估CNR。
   **为什么读：** 可借鉴频域/子带解耦加相位一致性边缘保护的思路，以及结构保真的对照评估方式；需注意评估主要基于模拟图像，真实采集证据待确认。
   [阅读论文](https://doi.org/10.1177/01617346261441786)
