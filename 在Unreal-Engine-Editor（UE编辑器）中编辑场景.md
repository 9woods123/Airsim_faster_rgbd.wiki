## 🔧 安装 Visual Studio 2022

本工程基于 **Visual Studio 2022** 编译，确保安装了该版本并选择必要的 SDK，以避免缺少依赖的错误。

![屏幕截图 2025-04-29 091853](https://github.com/user-attachments/assets/1d955009-a181-46e7-b6f3-93efa9bc4a66)

---
![屏幕截图 2025-04-29 091909](https://github.com/user-attachments/assets/45df2b32-e76b-41e2-bd52-06febd17fc8f)

---
![屏幕截图 2025-04-29 085820](https://github.com/user-attachments/assets/2f42c946-192a-4979-9b3a-08ef3c311f51)

---

## 🔧 自行编译项目（Windows）

### ✅ 步骤概览

1. 克隆项目：

```bash
git clone https://github.com/9woods123/Airsim_faster_rgbd.git
```

2. 打开 Unreal Editor，加载 `uav_sim.uproj` 项目。
3. 右键生成 Visual Studio 项目（确保安装 Visual Studio 2022）。
4. 双击打开 `uav_sim.sln`，选择 **开发者编辑器（Development Editor）** 和 **Win64** 配置。
   ![image](https://github.com/user-attachments/assets/6b9d2e54-b77e-4edc-8785-a437896804cd)
5. 使用 `Ctrl + Shift + B` 编译项目，成功后双击 `uav_sim.uproj` 即可运行。

---

## 🎮 Unreal 设置建议

为了获得更好的性能和帧率，请确保取消固定帧率限制：

```text
Project Settings > Engine > General Settings
Framerate > Use Fixed Frame Rate = false
```

---
