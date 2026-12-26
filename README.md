# DigiVision 软件下载

[产品官网](https://henrykou884-source.github.io/DigiVision-Portal/) · [两页使用手册](https://github.com/henrykou884-source/DigiVision-Releases/releases/download/desktop-20261226.1/DigiVision-Quickstart-ZH.pdf) · [SHA-256 校验值](https://github.com/henrykou884-source/DigiVision-Releases/releases/download/desktop-20261226.1/SHA256SUMS.txt)

| 产品 | Windows x64 | macOS Apple 芯片 |
| --- | --- | --- |
| DigiVision 平台 | [在线安装器](https://github.com/henrykou884-source/DigiVision-Releases/releases/download/desktop-20261226.1/DigiVision-Platform-Windows-x64-Online.exe) | [安装镜像](https://github.com/henrykou884-source/DigiVision-Releases/releases/download/desktop-20261226.1/DigiVision-Platform-macOS-arm64.dmg) |
| DigiVision-VIMA | [在线安装器](https://github.com/henrykou884-source/DigiVision-Releases/releases/download/desktop-20261226.1/DigiVision-VIMA-Windows-x64-Setup.exe) | [安装镜像](https://github.com/henrykou884-source/DigiVision-Releases/releases/download/desktop-20261226.1/DigiVision-VIMA-macOS-arm64.dmg) |
| DigiVision-SOP | [CPU 安装包](https://github.com/henrykou884-source/DigiVision-Releases/releases/download/desktop-20261226.1/DigiVision-SOP-Windows-x64-CPU-Setup.exe) | [安装镜像](https://github.com/henrykou884-source/DigiVision-Releases/releases/download/desktop-20261226.1/DigiVision-SOP-macOS-arm64.dmg) |

### 本次更新

- 三款软件统一登录页、主页和操作界面的配色、导航与控件。
- VIMA 工程视图新增带文字的工具栏、流程节点快捷配置和可折叠条件分支。模型推理参数支持实时预览。
- 安装前请保存项目并备份数据。新设备需按产品要求重新办理授权。

### 选择产品

- **DigiVision 平台**　用于整理数据、标注缺陷、训练模型和管理版本。
- **DigiVision-VIMA**　用于外观检测与尺寸测量。可选 3D 模块仍在规划中。
- **DigiVision-SOP**　用于装配步骤核验与异常追溯，首次使用需要设备证书和独立的工位账号。

### 是否需要安装平台

VIMA 和 SOP 都可单独运行。仅需要现场检测或工序核验时，直接安装相应客户端。需要在电脑上集中管理项目、数据集和模型时，安装 DigiVision 平台本机版。企业内网部署需单独评估项目环境，SaaS 暂未开放。详见[平台部署方式](https://henrykou884-source.github.io/DigiVision-Portal/platform.html#deployment)。

### 安装与升级

先停止采集与训练，退出旧版并备份整个工作区。请保留原数据目录和授权文件。原检测客户端升级后请从 DigiVision-VIMA 图标进入。在 Mac 上确认项目和授权后，再移走原应用图标。平台与 VIMA 共用同一用户的现场数据，同一工位请一次只启动一款。

- **Windows x64**　平台和 VIMA 为在线安装程序，首次下载约 463 MiB 检测服务，平台还需约 2.64 GB 基础组件。按提示设置管理员密码。SOP 为独立 CPU 安装包。海康工业相机需另装 [MVS 驱动](https://www.hikrobotics.com/cn/machinevision/service/download/?module=0)。
- **Apple 芯片 Mac**　打开 DMG 并将应用拖入「应用程序」。平台要求 macOS 15 或更高版本，VIMA 要求 macOS 14 或更高版本。USB 相机请允许系统相机访问。工业相机可通过厂商软件将图像保存到「采集同步」指定的目录。
- **校验**　试用包未做商业签名，Mac 版未经 Apple 公证。请核对 SHA-256 并遵循所在单位的软件安装要求。

### 第一次运行

使用本机管理员账号时，从首页选择「平台工作台」，点击「进入平台」。如果看到「鼎捷云登录」，请切换到「本机登录」。现场工作站与 SOP 各自管理登录信息。

1. 打开平台或 VIMA 的「合成样本体验」，使用内置的 36 张样本和演练模型。点击「检测一组新样本」，到「异常复核」查看 NG。此模式无需账号和相机。
2. 在「现场工作站」中按提示设置本机密码并申请测试授权。连接相机、标注样本并划分训练集和验证集。训练通过验证后点击「一键部署」。使用独立样本确认误报、漏检和运行节拍。现场工作站支持兼容的 YOLO11 Nano、YOLOv8 Nano 目标检测模型，真实项目仍使用测试激活流程。
3. SOP 在「设备管理」中接入相机，创建并发布配方，进入「实时检测」绑定工位，使用「运行追溯」复核异常。
