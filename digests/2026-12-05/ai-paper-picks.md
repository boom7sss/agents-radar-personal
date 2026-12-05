# 超声课题精读 · 2026-12-05

> 从近几年已发表的期刊和会议论文中择优，重点关注超声去噪、去散斑和去噪质评。

1. **Generalized Apodization Design With Learned Complex-Valued Weights for High-Frame-Rate Ultrasound Beamforming.** · `IEEE transactions on ultrasonics · 2026`
   **做什么：** 监督学习设计DAS复数接收变迹权重；用1或3角度RF配31角度复合参考训练，在体模、肌骨和颈动脉数据测试。
   **为什么读：** 频域/多角度补偿思路可迁移到单角度去噪；其对照以复合图为金标准，不等于真实采集噪声下的结构保真。
   [阅读论文](https://doi.org/10.1109/tuson.2026.3718818)

2. **Distribution statistics apodization with cross-correlation applied to medical ultrasound imaging.** · `Scientific reports · 2026`
   **做什么：** 按2-2交替分双子孔径成像，再用二维能量归一化互相关加权，权衡分辨率与保留散斑；以仿真评估为主。
   **为什么读：** 散斑保留的显式权衡和子孔径互相关对照值得参考；证据限于仿真，缺真实噪声与医生评分，迁移前需体模/活体验证。
   [阅读论文](https://doi.org/10.1038/s41598-026-62245-4)
