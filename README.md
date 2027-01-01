# CardioPlane 磁共振扫描模拟器

## V1.0.3 离线安装包

**本项目免费提供，仅限非商业医学教学使用。** 安装时请阅读并同意使用声明。每次打开软件或网页版时，点击「同意并进入」后才能开始练习。选择「不同意」将停止启动。

选择与电脑系统、所需功能对应的一项即可。三个安装包都包含 21 个部位的基础病例，安装和练习均无需授权码。

| 系统 | 版本 | 下载 |
| --- | --- | --- |
| Windows 10 / 11，64 位 | 科室版 | [Windows 安装包，约 485 MiB](https://github.com/Liu-vibes/CardioPlane-Releases/releases/download/v1.0.3/CardioPlane-Department-v1.0.3-Windows-x64.exe) |
| macOS 12 及以上，Apple 芯片或 Intel | 个人版 · 测试版 | [Mac 安装包，约 476 MiB](https://github.com/Liu-vibes/CardioPlane-Releases/releases/download/v1.0.3/CardioPlane-Personal-v1.0.3-macOS-Universal.pkg) |
| macOS 12 及以上，Apple 芯片或 Intel | 科室版 · 测试版 | [Mac 安装包，约 484 MiB](https://github.com/Liu-vibes/CardioPlane-Releases/releases/download/v1.0.3/CardioPlane-Department-v1.0.3-macOS-Universal.pkg) |

[核对下载文件的 SHA-256](https://github.com/Liu-vibes/CardioPlane-Releases/releases/download/v1.0.3/SHA256SUMS.txt)　·　[在线体验个人版](https://cardiac-imaging-notes-cmr.pages.dev/)

个人版用于基础病例练习。科室版另有院内病例库、20 个 DICOM 导入模板和老师定位标准。乳腺练习从基础病例进入。GitHub 自动生成的 Source code 压缩包仅含仓库说明。

## 安装和升级

**Windows 科室版**  
先关闭旧版模拟器。双击 `.exe`，首次安装选择「安装」，升级选择「更新 / 修复」。更新时会保留旧程序备份和独立存放的院内病例、老师标准。请使用 .NET Framework 4.8 和 Microsoft Edge WebView2 运行时。安装包未使用 Windows 发布者证书签名。

**Mac 个人版和科室版**  
双击 `.pkg` 安装，从「应用程序」打开 CardioPlane Personal 或 CardioPlane Department。新版通过独立窗口运行。**旧版保存在浏览器中的院内病例和老师标准不会自动迁入。** 升级前请保留原始资料及原浏览器配置。

Mac 版已检查安装包结构、两种芯片的启动程序和内置资源读取，尚未在 Mac 真机试装，未完成 Apple Developer ID 签名和公证。建议先在测试电脑上验证安装、选取文件和病例复练。

## 使用声明

1. 本项目免费提供，仅限非商业医学教学使用。
2. 未经许可，禁止逆向工程、解包、资源提取、拆分内部影像资源、二次分发。
3. 本软件仅为医学影像教学演示工具，不可用于临床诊断，不能替代正规影像检查与临床医师诊断意见。
4. 项目内影像资源遵循对应原始数据集许可协议，使用者需遵守来源许可及国家相关法律法规。
5. 如违反上述使用约定，由此产生的全部相关责任由使用者自行承担。

## 资源保护与病例使用

安装版对程序内的教学页面、脚本、病例索引和影像加密保存。自行导入的病例及旧版副本不在这项加密保护范围内。

请用模拟资料登记。导入本院病例前，请完成教学授权和脱敏复核，妥善保存原始文件。请勿在公开反馈或截图中披露患者信息。

## 文件校验

Windows 可在 PowerShell 中运行 `Get-FileHash -Algorithm SHA256 -LiteralPath "安装包路径"`。Mac 可在终端中运行 `shasum -a 256 "安装包路径"`。将结果与本页链接中的 `SHA256SUMS.txt` 对照。
