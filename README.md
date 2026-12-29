# DigiVision 工作台

[在线查看客户操作手册](https://henrykou884-source.github.io/DigiVision-Portal/manual.html)　·　[PDF 手册](https://henrykou884-source.github.io/DigiVision-Portal/DigiVision-Workbench-Guide.pdf)

登录工作台后点「使用帮助」即可离线阅读。Windows 也可按 F1，Mac 可打开「帮助」菜单。

[访问官网](https://henrykou884-source.github.io/DigiVision-Portal/)　·　[首次使用指南](https://henrykou884-source.github.io/DigiVision-Portal/#guide)　·　[下载工作台](https://henrykou884-source.github.io/DigiVision-Portal/#downloads)

一台电脑即可采集、标注、训练、验证、部署、检测和追溯。无需连接 Mac mini 或企业服务器。按操作系统下载一个安装包即可。

| 系统 | 安装包 |
| --- | --- |
| Windows 10 2004 及以上或 Windows 11，需 WebView2 和 .NET Framework 4.8 | [Windows x64](https://github.com/henrykou884-source/DigiVision-Releases/releases/download/workbench-20261230.1/DigiVision-Workbench-Windows-x64-Setup.exe) |
| macOS 14 及以上，Apple 芯片 | [macOS arm64](https://github.com/henrykou884-source/DigiVision-Releases/releases/download/workbench-20261230.1/DigiVision-Workbench-macOS-arm64.dmg) |

## 云端 AI 复判（可选）

1. 本机管理员打开「结果追溯」，选择一条检测记录，点击「AI 复判 → 云端设置」。
2. 填入贵司的 [OpenAI 项目 API 密钥](https://platform.openai.com/api-keys) 并保存。需要 GPT-5.4 mini 调用权限和可用额度，费用计入贵司项目。安装包不含密钥。
3. 预览待发图像、良品参照和工艺统计。请先核实数据外发权限。确认发送后，OpenAI 提供缺陷复判、异常原因分析和工艺验证建议。
4. 回到本机用验证样本复测。工作台保留原判和生产参数，由工程师决定是否调整。未配置密钥或断网时，本机检测与人工复核照常使用。

[配置图解](https://henrykou884-source.github.io/DigiVision-Portal/manual.html#p17)　·　[查看复判报告](https://henrykou884-source.github.io/DigiVision-Portal/manual.html#p18)

首次使用请设置本机 admin 密码，再进入合成环件演练，可离线使用合成样件。现场检测需有效授权和兼容设备，企业归档可选，需单独配置。

[文件校验清单](https://github.com/henrykou884-source/DigiVision-Releases/releases/download/workbench-20261230.1/SHA256SUMS.txt)　·　两个安装包均未使用商业代码签名，Mac 版未经 Apple 公证，系统可能阻止启动。请按单位的软件安装要求操作。
