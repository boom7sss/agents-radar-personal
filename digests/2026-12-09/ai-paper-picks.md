# 超声课题精读 · 2026-12-09

> 从近几年已发表的期刊和会议论文中择优，重点关注超声去噪、去散斑和去噪质评。

1. **Ultrasound Plane Wave Imaging as an Inverse Problem With Joint Sparse-Based Regularized Solution.** · `Journal of ultrasound in medicine : official journal of the American Institute of Ultrasound in Medicine · 2025`
   **做什么：** 联合ℓ1与ℓ2,1频域正则的平面波逆问题重建，在PICMUS仿真、体模与在体数据上对比DAS、ℓ1及75波束复合。
   **为什么读：** 频域联合稀疏可作去散斑/保结构正则的设计对照；但指标为FWHM、CNR、gCNR、KS，未涉真实噪声建模或无参考质评。
   [阅读论文](https://doi.org/10.1002/jum.70095)

2. **Regularizing the inverse problem of ultrasound beamforming with non-local structure tensor total variation.** · `Ultrasonics · 2025`
   **做什么：** 将非局部结构张量全变分作为逆问题波束形成正则，利用局部结构与非局部自相似，从较少平面波重建高质量图像。
   **为什么读：** 非局部先验是可迁移的去噪正则模块；需注意其验证为平面波重建，非直接去散斑，且摘要未给出与去噪质评对照。
   [阅读论文](https://doi.org/10.1016/j.ultras.2025.107788)
