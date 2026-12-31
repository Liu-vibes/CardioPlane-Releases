# CardioPlane 磁共振扫描模拟器

**仅供非商业教学与个人学习使用。** 模拟器不能用于临床诊断或控制真实设备。

[在线体验个人版](https://cardiac-imaging-notes-cmr.pages.dev/)　·　[核对文件 SHA-256](https://github.com/Liu-vibes/CardioPlane-Releases/releases/download/v1.0.1/SHA256SUMS.txt)

| 系统 | 版本 | 下载安装包 |
| --- | --- | --- |
| Windows 10 / 11，64 位 | 科室版 | [Windows 安装包，约 485 MiB](https://github.com/Liu-vibes/CardioPlane-Releases/releases/download/v1.0.1/CardioPlane-Department-v1.0.1-Windows-x64.exe) |
| macOS 12 及以上，Apple 芯片或 Intel | 个人版 · 测试版 | [Mac 安装包，约 547 MiB](https://github.com/Liu-vibes/CardioPlane-Releases/releases/download/v1.0.1/CardioPlane-Personal-v1.0.1-macOS-Universal.pkg) |
| macOS 12 及以上，Apple 芯片或 Intel | 科室版 · 测试版 | [Mac 安装包，约 556 MiB](https://github.com/Liu-vibes/CardioPlane-Releases/releases/download/v1.0.1/CardioPlane-Department-v1.0.1-macOS-Universal.pkg) |

三个安装包均含 21 个部位的基础病例，支持离线练习，无需激活码。科室版另有院内病例库和 20 个 DICOM 导入模板，乳腺练习从基础病例进入。GitHub 自动生成的 Source code 压缩包仅包含仓库说明。

## V1.0.1 更新

- 在患者登记页选择「男」「女」或「未指定」。选定性别后，扫描界面会在模拟患者姓名旁显示。
- 首页和扫描界面增加非商业教学使用声明，支持中英文切换。
- 新增 Mac 个人版和科室版测试安装包。

本次为 V1.0 系列更新，模拟器界面仍显示 V1.0。

## 安装和使用

### Windows

需要 .NET Framework 4.8 和 Microsoft Edge WebView2 运行时。首次使用请运行 `.exe` 并选择「安装」。**已安装科室版的用户请先关闭模拟器，运行新版安装包，选择「修复」**，保留本机院内病例和老师的定位标准。安装包未使用 Windows 发布者证书签名。

### Mac 测试版

双击 `.pkg` 安装，再从「应用程序」打开 CardioPlane Personal 或 CardioPlane Department。程序在本机校验内置资源后，优先用 Chrome 打开离线页面，找不到 Chrome 时尝试 Safari。请使用同一浏览器和用户配置练习。更换浏览器或清除浏览器数据可能使已保存的病例和标准无法找回。

Mac 安装包已经过结构、双架构和网页功能检查，尚未在 Mac 真机试装，也未完成 Apple Developer ID 签名和公证。系统可能阻止安装。

### 教学数据

请用模拟资料登记。导入院内影像前，请确认已获得教学授权并完成脱敏复核。待界面显示「影像已保存」后再退出，并妥善保管原始文件。请勿在本仓库、反馈或截图中公开患者资料。

## 下载校验

在 Windows PowerShell 中运行 `Get-FileHash -Algorithm SHA256 -LiteralPath "安装包路径"`，或在 Mac 终端运行 `shasum -a 256 "安装包路径"`，将结果与下载页的 `SHA256SUMS.txt` 核对。
