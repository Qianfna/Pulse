# Pulse

Windows 硬件实时监测工具。查看 CPU、GPU、内存、存储与网络状态，使用实时曲线、自定义卡片、硬件详情、任务栏监测和内存清理。

## 两种界面，按偏好选择

**WinUI v0.7.17 与经典版 v0.6.9 是并行选择，两者都可下载。** 核心监测与工具功能相同，WinUI 版主要更换界面框架、控件和材质，并修复相关交互；版本号更高不表示多了一套监测功能，也不要求经典版用户升级。

| | WinUI 界面版 v0.7.17 | 经典界面版 v0.6.9 |
| --- | --- | --- |
| 界面 | WinUI 3 控件、云母 / 亚克力材质、系统标题按钮 | Win32 / Direct2D / DirectWrite 自绘界面 |
| 核心功能 | 实时监测、曲线、自定义卡片、硬件信息、任务栏、内存清理 | 同左 |
| 内存取舍 | 界面框架与材质带来更高的内存成本 | 更适合看重较低常驻内存占用的用户 |
| 外观与交互 | 统一系统风格；不提供经典版的光点主题和自定义动画选项，部分托盘交互有调整 | 保留原有主题与动画设置 |
| 系统与依赖 | Windows 11 x64；另需 Windows App Runtime 1.8 x64 | Windows 11 x64；无需 Windows App Runtime |

两版使用原有采样逻辑；缺失指标如实显示不可用。管理员权限不保证所有设备均能读取温度。实时曲线最多在内存保留 30 分钟，退出后释放，不保存监测历史数据库。实际内存占用随设备、页面、传感器与运行时长变化，不承诺固定数值。

## 下载

### WinUI v0.7.17

- [中文安装包](https://github.com/Qianfna/Pulse/releases/download/v0.7.17/Pulse-v0.7.17-Setup-x64.exe)
- [免安装 ZIP](https://github.com/Qianfna/Pulse/releases/download/v0.7.17/Pulse-v0.7.17-Windows-x64.zip)
- [SHA-256 校验文件](https://github.com/Qianfna/Pulse/releases/download/v0.7.17/SHA256SUMS.txt)
- [版本说明](https://github.com/Qianfna/Pulse/releases/tag/v0.7.17)

先按 [Microsoft 官方下载说明](https://learn.microsoft.com/windows/apps/windows-app-sdk/downloads-archive)安装 **Windows App Runtime 1.8 x64**，已有该运行时可跳过。ZIP 不包含也不会自动安装此运行时。完整解压后运行 `Pulse.exe`，保留同目录依赖和 `sensors` 文件夹。本版同时提供中文安装包与免安装 ZIP；安装包同样需要预先安装该运行时。

### 经典版 v0.6.9

- [中文安装包](https://github.com/Qianfna/Pulse/releases/download/v0.6.9/Pulse-v0.6.9-Setup-x64.exe)
- [免安装 ZIP](https://github.com/Qianfna/Pulse/releases/download/v0.6.9/Pulse-v0.6.9-Windows-x64.zip)
- [SHA-256 校验文件](https://github.com/Qianfna/Pulse/releases/download/v0.6.9/SHA256SUMS.txt)
- [版本说明](https://github.com/Qianfna/Pulse/releases/tag/v0.6.9)

安装包可选目录与快捷方式；卸载默认保留设置。ZIP 完整解压后运行 `Pulse.exe`。已有 v0.6.9 的用户可以继续使用。

切换版本前从托盘菜单正常退出正在运行的 Pulse；关闭主窗口会继续后台监测。建议两版使用各自目录，保留原有设置与布局，不覆盖旧程序或个人数据。启动时的管理员授权仍由 Windows UAC 确认。

## 界面

WinUI v0.7.17 性能总览（实际窗口捕获；材质会随系统透明效果与状态变化）：

![Pulse WinUI v0.7.17](screenshots/winui-v0.7.17.png)

经典版 v0.6.9：

![Pulse 经典版总览](screenshots/overview.png)

官网：[pulsemon.pages.dev](https://pulsemon.pages.dev/)。内存清理原理参考 [Mem Reduct](https://github.com/henrypp/memreduct/)，感谢 Henry++（henrypp）。
