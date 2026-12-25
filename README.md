# Pulse

Windows 性能监测工具，支持实时趋势、自定义卡片、任务栏监测和内存清理。经典与 WinUI 两种界面共用一套设置与传感器。

## 下载

- [v0.8.13 预发布候选版](https://github.com/Qianfna/Pulse/releases/tag/v0.8.13)：包含中文安装包、免安装 ZIP 和 SHA-256 校验文件。
- [v0.8.9 正式版](https://github.com/Qianfna/Pulse/releases/tag/v0.8.9)：继续保留。
- [官网](https://pulsemon.pages.dev/)：界面实拍、更新日志与使用说明。

0.8.13 调整核心与界面进程边界、设置即时应用和低占用模式；修复分组拖动排序、横条 DPI 几何、瞬时重连期间曲线清空等问题。自定义简称支持中英文、数字和常见符号，最多 64 字符。详见对应发布说明。

![Pulse v0.8.13 经典界面实际窗口](screenshots/overview.png)
![Pulse v0.8.13 WinUI 实际窗口](screenshots/winui-v0.8.13.png)
![Pulse v0.8.13 自定义卡片](screenshots/customize.png)
![Pulse v0.8.13 偏好设置](screenshots/settings.png)

## 使用说明

系统目标为 Windows 10 / 11 x64。安装包内置微软官方 Windows App Runtime 1.8 x64，缺失时按系统授权安装；ZIP 不包含该运行时，WinUI 需要另装，经典界面无需它。0.8.13 候选版使用独立安装目录，不替换正式版。

CPU 温度等读数取决于设备、驱动和权限，必要时通过 Windows UAC 以管理员权限启动。实时曲线仅保留最近 30 分钟的内存数据。请备份配置、从托盘正常退出需要关闭的旧实例，再安装或完整解压到新目录。

0.8.13 完整设备兼容性、所有 DPI 的真实交互、完整安装/卸载与长时间稳定性验收尚未完成，因此标记为预发布。截图是实际运行窗口，数值不构成性能提升承诺。

本仓库用于公开发行包、使用说明和截图，不包含产品源码。使用与再分发须遵守 [LICENSE](LICENSE) 及包内第三方许可。
