# Pulse

在 Windows 任务栏显示 CPU、GPU、内存等实时数据，支持文字、圆环和横条样式。也可打开主窗口查看趋势、自定义卡片和内存清理。经典与 WinUI 两种界面共用一套设置与传感器。

## 下载

- [v0.8.13 正式版](https://github.com/Qianfna/Pulse/releases/tag/v0.8.13)：包含中文安装包、免安装 ZIP 和 SHA-256 校验文件。
- [v0.8.9 历史版本](https://github.com/Qianfna/Pulse/releases/tag/v0.8.9)：继续保留。
- [官网](https://pulsemon.pages.dev/)：界面实拍、更新日志与使用说明。

0.8.13 调整核心与界面进程边界、设置即时应用和低占用模式；修复分组拖动排序、横条 DPI 几何、瞬时重连期间曲线清空等问题。自定义简称支持中英文、数字和常见符号，最多 64 字符。详见对应发布说明。

### 任务栏实拍

文字

![任务栏文字样式](screenshots/taskbar-real-text.png)

圆环

![任务栏圆环样式](screenshots/taskbar-real-ring.png)

横条

![任务栏横条样式](screenshots/taskbar-real-bar.png)

### 主窗口

![Pulse v0.8.13 经典界面实际窗口](screenshots/overview.png)
![Pulse v0.8.13 WinUI 实际窗口](screenshots/winui-v0.8.13.png)
![Pulse v0.8.13 自定义卡片](screenshots/customize.png)
![Pulse v0.8.13 偏好设置](screenshots/settings.png)

## 使用说明

系统目标为 Windows 10 / 11 x64。安装包内置微软官方 Windows App Runtime 1.8 x64，缺失时按系统授权安装；ZIP 不包含该运行时，WinUI 需要另装，经典界面无需它。0.8.13 安装到新的空目录，保留旧版与个人配置。

CPU 温度等读数取决于设备、驱动和权限，必要时通过 Windows UAC 以管理员权限启动。实时曲线仅保留最近 30 分钟的内存数据。请备份配置、从托盘正常退出需要关闭的旧实例，再安装或完整解压到新目录。

0.8.13 的完整设备兼容性、所有 DPI 的真实交互、完整安装/卸载与长时间稳定性验收尚未完成，公开发布状态为正式版，未测范围仍如实保留。截图是实际运行窗口，数值不构成性能提升承诺。

本仓库用于公开发行包、使用说明和截图，不包含产品源码。使用与再分发须遵守 [LICENSE](LICENSE) 及包内第三方许可。
