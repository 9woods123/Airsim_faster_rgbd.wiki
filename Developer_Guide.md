## 📦 使用预编译版本（推荐）

我们提供了一个 **可直接运行的 Unreal 可执行文件版本**，用户无需额外配置，方便快捷。

### ✅ 运行方式（Linux）

1. 访问 [Releases 页面](https://github.com/9woods123/Airsim_faster_rgbd/releases) 下载 Linux 版本压缩包。
2. 解压后进入目录，并执行以下命令启动游戏：

```bash
./uav_sim.sh
```

如果遇到权限问题，使用以下命令修复：

```bash
chmod +x uav_sim.sh
```

### ✅ 使用提示

- 默认支持 **AirSim RPC 接口** 和 **优化后的 RGBD 相机接口**。
- 可与 ROS 桥接项目 [`cmd2airsim`](https://github.com/9woods123/cmd2airsim.git) 配合使用。
- 按 `C` 键可打开/关闭 RGBD 相机 UI 面板。  
  ![UI 面板](https://github.com/user-attachments/assets/8560bb4b-0a2f-4aac-9701-754b31dbb529)

---