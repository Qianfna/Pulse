# Pulse

Windows 硬件实时监测工具。查看 CPU、GPU、内存、存储与网络状态，使用实时曲线、自定义卡片、硬件详情、任务栏读数与内存清理。

## v0.8.9：一个包，两种界面

经典与 WinUI 现已合并到同一个安装包和 ZIP，在“偏好设置 → 外观与显示 → 界面”中选择后切换，共享设置、卡片布局与传感器。

| 界面 | 外观 | 运行时 |
| --- | --- | --- |
| 经典 | Win32 / Direct2D / DirectWrite，统一纯黑；较低界面资源开销 | 无需 Windows App Runtime |
| WinUI | WinUI 3 系统控件，材质按系统能力回退 | Windows App Runtime 1.8 x64 |

两种界面保留相同的核心监测与工具功能。WinUI 框架的内存成本更高，实际占用随设备、页面及运行时长变化。实时曲线只在内存保留最近 30 分钟，退出后释放，不保存读数历史。

## 下载与安装

- [v0.8.9 中文安装包](https://github.com/Qianfna/Pulse/releases/download/v0.8.9/Pulse-v0.8.9-Setup-x64.exe)
- [v0.8.9 免安装 ZIP](https://github.com/Qianfna/Pulse/releases/download/v0.8.9/Pulse-v0.8.9-Windows-x64.zip)
- [SHA-256 校验文件](https://github.com/Qianfna/Pulse/releases/download/v0.8.9/SHA256SUMS.txt)
- [完整更新说明](https://github.com/Qianfna/Pulse/releases/tag/v0.8.9)

支持 Windows 10 / 11 x64。安装包内置微软官方 **Windows App Runtime 1.8 x64**，仅在缺失时离线安装。ZIP 不包含此运行时，使用 WinUI 前请按 [Microsoft 官方说明](https://learn.microsoft.com/windows/apps/windows-app-sdk/downloads) 安装；经典界面无需它。

ZIP 完整解压后运行根目录 `Pulse.exe`，保留 `WinUI`、`sensors` 及依赖文件。切换界面后正常重启程序；不要只复制单个 EXE。

升级前请从托盘菜单正常退出旧版并备份原目录、设置及布局。安装包支持选择目录和快捷方式，卸载默认保留偏好与卡片布局。启动授权由 Windows UAC 确认；管理员权限不保证所有设备都能读取温度，缺失指标按实际状态显示。

## 本次更新

修复设置页拖动滚动条时文字跟随延迟、控件上滚轮偶尔不响应，以及侧栏收放时文字串位和重叠。设置改为三个标签，保留任务栏排序、独立温度配色、HEX 和浮动选色板；改进 Windows 10 任务栏与 WinUI 显示兼容。

## 界面

以下为 v0.8.9 实际程序在隔离 QA 中的窗口截图，显示本机采集读数；材质随系统能力和设置变化。

![Pulse v0.8.9 WinUI 总览](screenshots/winui-v0.8.9.png)

![Pulse v0.8.9 经典界面](screenshots/overview.png)

![Pulse v0.8.9 偏好设置](screenshots/settings.png)

[官网](https://pulsemon.pages.dev/) · [作品介绍](https://qianfan.pro/projects/pulse/) · [历次发布](https://github.com/Qianfna/Pulse/releases)

内存清理原理参考 [Mem Reduct](https://github.com/henrypp/memreduct/)，感谢 Henry++（henrypp）。
