# YBBubble 客户端发布页

本页提供 YBBubble Windows 客户端正式版本的公开下载与校验文件。

## 下载

- 在 Releases 页面选择需要的正式版本。
- Windows 64 位便携版文件名为 `YBBubble_<版本号>_x64-portable.exe`。
- 每个正式版本同时提供 `SHA256SUMS.txt`，用于校验安装包完整性。
- 请只从官方公告或本发布页提供的地址下载，不要运行来源不明或文件名异常的附件。

## 校验下载文件

在 PowerShell 中计算安装包的 SHA-256，并与同一版本的 `SHA256SUMS.txt` 对照：

```powershell
Get-FileHash -Algorithm SHA256 .\YBBubble_<版本号>_x64-portable.exe
Get-Content .\SHA256SUMS.txt
```

两者应完全一致。校验不一致时请删除文件并重新从官方地址下载。

## 说明

本发布页仅提供正式客户端安装包、校验文件和面向用户的版本说明，不包含源代码或开发资料。
