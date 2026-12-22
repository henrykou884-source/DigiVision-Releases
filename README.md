# DigiVision · 软件下载

[产品中心](https://henrykou884-source.github.io/DigiVision-Portal/) · [R2 版本说明](https://github.com/henrykou884-source/DigiVision-Releases/releases/tag/clients-2026.12.22-r2) · [SHA-256 校验值](https://github.com/henrykou884-source/DigiVision-Releases/releases/download/clients-2026.12.22-r2/SHA256SUMS-R2.txt)

| 产品 | Windows x64 | macOS Apple 芯片 |
| --- | --- | --- |
| DigiVision 平台 | [在线安装器 · 7.1 MiB](https://github.com/henrykou884-source/DigiVision-Releases/releases/download/clients-2026.12.22-r2/DigiVision-Platform-Windows-x64-Online-R2.exe) | [DMG · 1.14 GiB](https://github.com/henrykou884-source/DigiVision-Releases/releases/download/clients-2026.12.22-r2/DigiVision-Platform-macOS-arm64-R2.dmg) |
| DigiVision 缺陷检测 | [安装包 · 463.3 MiB](https://github.com/henrykou884-source/DigiVision-Releases/releases/download/clients-2026.12.22-r2/DigiVision-Inspect-Windows-x64-Setup-R2.exe) | [DMG · 175.0 MiB](https://github.com/henrykou884-source/DigiVision-Releases/releases/download/clients-2026.12.22-r2/DigiVision-Inspect-macOS-arm64-R2.dmg) |
| DigiVision SOP 智能工位 | [安装包 · 224.7 MiB](https://github.com/henrykou884-source/DigiVision-Releases/releases/download/clients-2026.12.22-r2/DigiVision-SOP-Windows-x64-CPU-Setup-R2.exe) | [DMG · 248.1 MiB](https://github.com/henrykou884-source/DigiVision-Releases/releases/download/clients-2026.12.22-r2/DigiVision-SOP-macOS-arm64-R2.dmg) |

DigiVision 桌面端 · 2026.12.22 R2

三个产品均采用新版深色主题。安装后请在启动或登录区核对「UI R2」。官网产品中心使用模拟数据说明功能，实际工作区依据账号、项目和设备显示。旧版下载记录仅供回退。

### DigiVision 平台
- Windows x64 使用 R2 在线安装器。先关闭旧版并备份工作区，确认后从原发布方下载约 2.64 GB 的基础组件，校验完整性并安装，再写入和核验随包提供的新版界面。安装完成后从开始菜单打开。
- macOS 15 及以上的 Apple 芯片电脑可下载 DMG。先退出旧版，再将应用拖入「应用程序」。云登录需使用本单位提供的配置，已有主题选择保留，可在登录页切换深浅色。

### DigiVision 缺陷检测
- Windows x64 需在干净的测试机上以管理员身份安装。初次设置 admin 密码，长度为 12 至 64 位。若已有旧版数据库或服务，安装会停止，请保留原始数据。海康相机需另装 [MVS 5.1.0](https://www.hikrobotics.com/cn/machinevision/service/download/?module=0)。
- macOS 14 及以上的 Apple 芯片电脑支持本地图像与 CPU 推理。将应用拖入「应用程序」，首次启动按提示设置密码及激活。使用工业相机或依赖 Windows 的硬件时请选用 Windows 版。

### DigiVision SOP 智能工位
Windows x64 为 CPU 安装包，Mac 版适用于 Apple 芯片。按原设备授权流程激活后导入工位配方。

### 安装前检查
请仅下载带 R2 的安装附件。比对 SHA256SUMS-R2.txt 并保留旧版备份。试用包未做商业代码签名，Mac 版本使用临时签名且未经 Apple 公证。请遵循企业安装策略。生产导入前仍需验证模型、设备、授权、现场节拍及回退。

本仓库仅托管发行说明和安装附件。
