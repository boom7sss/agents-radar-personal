# 超声课题精读 · 2026-11-28

> 从近几年已发表的期刊和会议论文中择优，重点关注超声去噪、去散斑和去噪质评。

1. **Wavelet-enhanced autoencoder based image denoising with CNN fusion.** · `Scientific reports · 2026`
   **做什么：** 卷积自编码器与多级自适应小波滤波并联，CNN融合两路特征去噪；在公开数据集及含高斯/散斑噪声的胎儿超声数据上评测。
   **为什么读：** 频域/子带分离思路可迁移：将超声子带结构分量与噪声分量分开建模再融合，但需以真实采集散斑验证、加无参考质评与结构保真指标，不能仅凭合成噪声PSNR与SSIM。
   [阅读论文](https://doi.org/10.1038/s41598-026-47179-1)

2. **A spatiotemporal structural-feature non-local means denoising approach for contrast-free ultrasound microvascular imaging.** · `Ultrasonics · 2026`
   **做什么：** st-SFNLM以结构特征相似度替代逐像素块距离，在时空域去噪，用于无对比剂微血管成像，降低复杂度并抗TGC强度变化。
   **为什么读：** 可借鉴其结构特征相似度与时空联合搜索的思路，可用于真实采集cf-UMI数据；但需查其质评方式及下游微血管可见性验证，避免仅凭视觉平滑判定收益。
   [阅读论文](https://doi.org/10.1016/j.ultras.2026.108077)
