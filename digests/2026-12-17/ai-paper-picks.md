# 超声课题精读 · 2026-12-17

> 从近几年已发表的期刊和会议论文中择优，重点关注超声去噪、去散斑和去噪质评。

1. **Robust functional ultrasound imaging in the awake and behaving brain: A systematic framework for motion artifact removal.** · `Imaging neuroscience (Cambridge, Mass.) · 2026`
   **做什么：** 在 4 个数据集的清醒小鼠颅脑 fUSI 上系统比较 792 种去噪方案，含杂波滤波、剔除、频带滤波与混杂回归，并评估功能连接保真。
   **为什么读：** 自适应杂波滤波与 aCompCor 优于高通/带通固定设置，可作超声去噪对照的基准；但对象为 fUSI 信号，非 B 模式散斑去除，迁移需验证。
   [阅读论文](https://doi.org/10.1162/imag.a.1191)

2. **A Contrast-Enhanced Null Subtraction Imaging Method Using Dynamic DC Bias in Ultrafast Ultrasound Imaging.** · `IEEE transactions on ultrasonics, ferroelectrics, and frequency control · 2025`
   **做什么：** 用 GCF 与 sigmoid 构造动态直流偏置改进空减法波束形成的散斑与对比度，在仿真、体模与在体验证。
   **为什么读：** 直接针对散斑质量与对比度改善，有体模+在体证据；属波束形成前处理，若课题固定在已成像数据上需注意无法回退到 RF 阶段。
   [阅读论文](https://doi.org/10.1109/tuffc.2025.3558017)
