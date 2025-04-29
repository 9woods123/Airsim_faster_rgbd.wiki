
## 安装 Epic Games 和 Unreal Engine 4.27.2

在开始编译项目之前，需要确保你已经安装了 **Unreal Engine 4.27.2**，可以通过 **Epic Games Launcher** 安装。

### 步骤：

1. **下载 Epic Games Launcher**  
   访问 [[Epic Games 官方网站](https://www.epicgames.com/store/en-US/download)](https://www.epicgames.com/store/en-US/download)，下载并安装 **Epic Games Launcher**。

2. **安装 Unreal Engine 4.27.2**  
   - 打开 **Epic Games Launcher**，登录或创建一个账号。
   - 在 **Library** 标签页中，点击 **Add Versions** 按钮。
   - 选择 **4.27.2** 版本并安装。

3. **设置 Unreal Engine 为默认版本（可选）**  
   安装完成后，您可以将 Unreal Engine 4.27.2 设置为默认版本，以确保项目能够兼容并正确运行。

### 验证安装

在 **Epic Games Launcher** 中找到安装的 **Unreal Engine 4.27.2**，并启动 Unreal Editor，确认安装成功。

---

## 安装 Visual Studio 2022

本工程基于 **Visual Studio 2022** 编译，确保安装了该版本并选择必要的 SDK，以避免缺少依赖的错误。

![屏幕截图 2025-04-29 091853](https://github.com/user-attachments/assets/1d955009-a181-46e7-b6f3-93efa9bc4a66)
![屏幕截图 2025-04-29 091909](https://github.com/user-attachments/assets/45df2b32-e76b-41e2-bd52-06febd17fc8f)
![屏幕截图 2025-04-29 085820](https://github.com/user-attachments/assets/2f42c946-192a-4979-9b3a-08ef3c311f51)

---

## 自行编译项目（Windows）

### 步骤概览

1. 克隆项目：

```bash
git clone https://github.com/9woods123/Airsim_faster_rgbd.git
```

2. 打开 Unreal Editor，加载 `uav_sim.uproj` 项目。
3. 右键生成 Visual Studio 项目（确保安装 **Visual Studio 2022**）。
4. 双击打开 `uav_sim.sln`，选择 **开发者编辑器（Development Editor）** 和 **Win64** 配置。  
   ![image](https://github.com/user-attachments/assets/6b9d2e54-b77e-4edc-8785-a437896804cd)
5. 使用 `Ctrl + Shift + B` 编译项目，成功后双击 `uav_sim.uproj` 即可运行。

---

## Unreal 设置建议

为了获得更好的性能和帧率，请确保取消固定帧率限制：

```text
Project Settings > Engine > General Settings
Framerate > Use Fixed Frame Rate = false
```

---

## 使用预编译版本（推荐）

我们提供了一个 **可直接运行的 Unreal 可执行文件版本**，用户无需额外配置，方便快捷。

### 运行方式（Linux）

1. 访问 [[Releases 页面](https://github.com/9woods123/Airsim_faster_rgbd/releases)](https://github.com/9woods123/Airsim_faster_rgbd/releases) 下载 Linux 版本压缩包。
2. 解压后进入目录，并执行以下命令启动游戏：

```bash
./uav_sim.sh
```

如果遇到权限问题，使用以下命令修复：

```bash
chmod +x uav_sim.sh
```

