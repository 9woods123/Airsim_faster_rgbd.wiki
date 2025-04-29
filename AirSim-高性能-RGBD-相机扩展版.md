
# AirSim 高性能 RGBD 相机扩展版

## 项目简介

本项目基于 [[AirSim](https://github.com/microsoft/AirSim)](https://github.com/microsoft/AirSim) 开发，深度优化了相机系统，特别适合实时仿真任务，尤其在 **SLAM**、**视觉导航**、**视觉控制** 等机器人应用场景中表现优异。

---

## 核心改进

- **重构相机渲染管线**：提升性能，优化数据传输和处理。
- **RGB + Depth 同步输出**：在 RTX 3060 上提供 **30Hz 的输出**，分辨率为 1080×720。
- **与原版 AirSim 比较**：原版仅支持约 **5Hz** 的输出。

