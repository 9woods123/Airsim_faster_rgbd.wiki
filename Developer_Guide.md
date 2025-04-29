## **在自定义地图中使用Airsim飞机**

若希望在自己的地图关卡中使用优化后的Airsim飞机，必须按照[安装指南](Installation)中的操作完成UE Editor的安装，并按以下步骤操作：

### 操作步骤

1. 创建或打开你的地图关卡。
2. 拖入 `PlayerStart`。
3. 在地图设置中，将 **GameMode** 设置为 `AirSimGameMode`。

   ![GameMode 设置](https://github.com/user-attachments/assets/ff8d6183-fbb9-4367-af41-31352230507d)

### 设置地图为默认加载

```text
Project Settings > Maps & Modes > 
Editor Startup Map / Game Default Map
```

第一次运行会有点卡，可以手动点击"构建"来构建世界场景中的光照和渲染，然后点"运行"开始游戏。
![1745921059138](https://github.com/user-attachments/assets/a16822e8-86cf-4090-b0fc-4cf36e8a5c34)


---

## **修改传感器或 AirSim 插件**

若需要修改传感器或插件逻辑，可参考以下步骤：

### 显示插件内容

1. 打开内容浏览器，点击左上角的 “视图选项”。
2. 勾选 **显示插件内容（Show Plugin Content）**，即可查看 `AirSim` 插件相关内容。

   ![插件内容](https://github.com/user-attachments/assets/60275d54-1c24-454c-bc4e-676c2f2cf6d7)

### 查找并修改相机蓝图

1. 启用路径面板，点击左上角的文件夹图标。
2. 搜索 `sensor`，即可查找到相机蓝图资源。

   ![搜索相机蓝图](https://github.com/user-attachments/assets/44e782f1-7242-45a6-bf31-92ff09ca63cc)

### 修改相机参数

1. 打开 `BP_RGB_Camera` 蓝图，选择 `rgbCapture` 组件。
2. 在右侧的细节面板中，可调整发送频率和 UDP 端口。
   - 请注意：**修改端口时需与 ROS 接收节点保持一致**，建议避免修改端口设置。

   ![相机参数](https://github.com/user-attachments/assets/50a3cdc7-599f-47ca-ba68-d1aedb892d6b)

![1745921107647](https://github.com/user-attachments/assets/ac619a2a-80d1-4601-8e54-386f2381dbf9)

/Sensor/render_target/rgb_rt.rgb_rt
![1745921216152](https://github.com/user-attachments/assets/a2f4f212-921c-47f3-971d-1fff815931f3)

Depth 相机的设置同理.

---


## **ROS 集成支持**

本项目提供 ROS 集成功能，可以通过以下桥接项目与 ROS 高效集成：

 [`cmd2airsim`](https://github.com/9woods123/cmd2airsim.git)

该项目可以实时将优化后的 RGBD 相机图像发布到 ROS，适用于视觉 SLAM、避障、跟踪等应用。

## **软件跨平台打包**

设置打包版本为开发版（development）

![屏幕截图 2025-04-29 163619](https://github.com/user-attachments/assets/a0316716-eea2-470c-adeb-5b10b650c18e)

选择打包到的平台为linux x86
![屏幕截图 2025-04-29 163554](https://github.com/user-attachments/assets/5dab9de5-bb71-4071-ba1d-52445e13e603)

点击后，如果你未安装交叉编译需要的编译器，则会自动弹窗到
https://dev.epicgames.com/documentation/en-us/unreal-engine/cross-compiling-for-linux-legacy?application_version=4.27

![image](https://github.com/user-attachments/assets/aa8ab987-9ad9-4c2d-9289-9f337b4ff7a6)

下载对应的编译器版本（4.27对应的是v19 clang-11.0.1-based）

按照这个网页的逻辑安装，并且验证，很简单，就两步。
https://dev.epicgames.com/documentation/en-us/unreal-engine/cross-compiling-for-linux?application_version=4.27


下载完后，重启编辑器，再重复上面的步骤，编译到linux上，显示输出日志，会发现正在编译。
![image](https://github.com/user-attachments/assets/16f269ee-c224-4e2e-bc57-4950374ce0eb)

编译成功：
![image](https://github.com/user-attachments/assets/5535e707-7161-4245-8269-4e8c2a1156a0)

编译成功后的使用同[安装指南](Installation)中使用预编译版本的操作。

