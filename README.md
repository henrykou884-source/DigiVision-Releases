# DigiVision · 软件下载

[产品中心](https://henrykou884-source.github.io/DigiVision-Portal/#downloads) · [安装说明](https://github.com/henrykou884-source/DigiVision-Releases/releases/tag/desktop-20261222.5) · [SHA-256 校验值](https://github.com/henrykou884-source/DigiVision-Releases/releases/download/desktop-20261222.5/SHA256SUMS.txt)

| 产品 | Windows x64 | macOS Apple 芯片 |
| --- | --- | --- |
| DigiVision 平台 | [在线安装器 · 350.1 MiB](https://github.com/henrykou884-source/DigiVision-Releases/releases/download/desktop-20261222.5/DigiVision-Platform-Windows-x64-Online.exe) | [DMG · 1.28 GiB](https://github.com/henrykou884-source/DigiVision-Releases/releases/download/desktop-20261222.5/DigiVision-Platform-macOS-arm64.dmg) |
| DigiVision 缺陷检测 | [在线安装器 · 350.1 MiB](https://github.com/henrykou884-source/DigiVision-Releases/releases/download/desktop-20261222.5/DigiVision-Inspect-Windows-x64-Setup.exe) | [DMG · 923.0 MiB](https://github.com/henrykou884-source/DigiVision-Releases/releases/download/desktop-20261222.5/DigiVision-Inspect-macOS-arm64.dmg) |
| DigiVision SOP 智能工位 | [CPU 安装包 · 224.7 MiB](https://github.com/henrykou884-source/DigiVision-Releases/releases/download/desktop-20261222.4/DigiVision-SOP-Windows-x64-CPU-Setup.exe) | [DMG · 247.8 MiB](https://github.com/henrykou884-source/DigiVision-Releases/releases/download/desktop-20261222.4/DigiVision-SOP-macOS-arm64.dmg) |

### 先体验，再接入现场

安装 **DigiVision 平台** 或 **DigiVision 缺陷检测** 其中一款即可。两个客户端都带有以下入口。

- **合成样本体验**　无需登录、授权或相机。使用 36 张内置样本，可从「在线检测」运行演练，检查 NG 结果，再到「训练部署」重新训练。此模式只接受内置样本。
- **现场工作站**　使用本机 admin 账号并申请测试授权。连接相机或导入样本，标注、划分训练集和验证集，训练后选择「一键部署」。模型须通过验证才能切换。在线检测的 NG 进入「异常复核」，人工确认后再用于训练。
- **原有工作台**　保留项目、算法、工单和设备管理等各自原有功能。SOP 智能工位仍独立安装与授权，下载沿用上一版。

### 安装要求

请先退出旧版并备份工作区。两款软件共用同一用户的现场工作目录，同一工位一次只开一个客户端。关闭应用前应停止采集并等待训练完成。

- **Windows x64**　建议使用全新测试机。两个安装器均需联网，按提示安装缺失的检测服务（约 463 MiB）并设置本机 admin 密码，平台另需下载约 2.64 GB 基础组件。安装完毕后从对应的新版快捷方式进入。内置 CPU 训练。海康工业相机需另装 [MVS](https://www.hikrobotics.com/cn/machinevision/service/download/?module=0)。
- **Apple 芯片 Mac**　平台要求 macOS 15 或以上，缺陷检测要求 macOS 14 或以上。将应用拖入「应用程序」。首次使用现场工作站设置独立的管理员密码。USB / UVC 设备请允许系统相机访问。专用工业相机可通过厂商软件将原图写入「采集同步」指定的目录。
- **试用范围**　目前支持兼容的 YOLO11 Nano、YOLOv8 Nano 目标检测模型。现场项目沿用测试激活流程，尚未接入正式商用许可证服务。请用独立实物样本复核准确率、漏检和节拍，演练结果不代表产线指标。
- **文件验证**　试用包未做商业签名，Mac 版未经 Apple 公证。请核对 SHA-256 并遵循所在单位的安装要求。
