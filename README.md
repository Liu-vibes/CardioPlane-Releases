# CardioPlane 磁共振扫描模拟器

**科室版 V1.0 · Windows 64 位 · 离线运行**

[下载安装包（约 485 MB）](https://github.com/Liu-vibes/CardioPlane-Releases/releases/download/v1.0.0/CardioPlane-Department-v1.0.0-Windows-x64.exe)　｜　[版本说明与校验文件](https://github.com/Liu-vibes/CardioPlane-Releases/releases/tag/v1.0.0)　｜　[在线体验个人版](https://cardiac-imaging-notes-cmr.pages.dev/)

## 能练习什么

- 21 个部位的基础病例，包含心脏、冠脉 MRA、乳腺、上腹部、肾脏及肾动脉等。
- 在参考图上调整定位框，模拟心电和呼吸门控、增强扫描与三点定位。
- 科室版提供 20 个 DICOM 导入模板。乳腺练习从基础病例进入。
- 老师可以保存定位标准，学员可在练习前选择标准。已保存教学影像的病例可从院内病例库再次打开。

## 安装和使用

1. 使用 Windows 10 或 11 的 64 位电脑，需有 .NET Framework 4.8 和 Microsoft Edge WebView2 运行时。
2. 下载上方的 `.exe` 安装程序，按向导完成安装。首次打开即可练习，无需激活码或启动密码。
3. 如需导入本院病例，请先完成教学授权和脱敏复核，再从「院内病例库」进入。等到界面显示「影像已保存」后再退出。

程序启动时会检查程序和内置病例的完整性。若校验失败，请关闭程序并重新运行原安装包修复。院内病例保存在当前电脑的 Windows 用户账户下，请妥善保管原始文件。

仅供教学和模拟练习使用，不能用于临床诊断或操作真实设备。请勿在仓库、反馈或截图中公开患者资料。

## 校验下载文件

安装包未使用 Windows 发布者证书签名。可在 PowerShell 中运行以下命令，将结果与发布页的 `SHA256SUMS.txt` 核对。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\CardioPlane-Department-v1.0.0-Windows-x64.exe"
```