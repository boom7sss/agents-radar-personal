# 超声课题精读 · 2026-12-24

> 从近几年已发表的期刊和会议论文中择优，重点关注超声去噪、去散斑和去噪质评。

1. **GLA-NeRF: global-local aligned neural radiance fields for multi-sweep freehand 3D ultrasound.** · `Physics in medicine and biology · 2026`
   **做什么：** 多扫查自由手3D超声的NeRF：全局-局部位姿解耦，针对切片重叠少与强视点相关散斑，指出纯光度监督不适定。
   **为什么读：** 对散斑建模有启发：把视点相关散斑显式列入损失不适定来源；但属三维重建场景，无去噪后质评或无参考指标，迁移需先验证散斑统计假设。
   [阅读论文](https://doi.org/10.1088/1361-6560/ae8e29)
