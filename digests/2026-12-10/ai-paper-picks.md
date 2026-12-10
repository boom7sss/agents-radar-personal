# 超声课题精读 · 2026-12-10

> 从近几年已发表的期刊和会议论文中择优，重点关注超声去噪、去散斑和去噪质评。

1. **Off-Grid Ultrasound Imaging by Stochastic Optimization.** · `IEEE transactions on ultrasonics, ferroelectrics, and frequency control · 2025`
   **做什么：** 将超声成像建模为离网逆散射问题，联合优化格点位置、反射率与声速；在体数据上报告横向分辨率与 gCNR 提升。
   **为什么读：** 可借鉴其声速联合估计与离网稀疏先验，检验去噪后是否引入结构伪影；证据来自合成与在体，未涉及散斑噪声建模。
   [阅读论文](https://doi.org/10.1109/tuffc.2025.3586377)

2. **A Deep Reinforcement Learning Based Region-Specific Beamformer for Sparse Arrays 3-D Ultrasound Imaging.** · `IEEE transactions on ultrasonics, ferroelectrics, and frequency control · 2025`
   **做什么：** 基于 DRL 逐像素选择波束形成器，在旁瓣区用自适应方法、散斑区用 DAS；在仿真与稀疏阵 STA 实验 RF 数据上验证。
   **为什么读：** 可按区域选择处理策略，启示去噪中散斑区与结构区的差异化处理；属波束形成域，迁移到图像域需重新定义区域判据。
   [阅读论文](https://doi.org/10.1109/tuffc.2025.3560872)
