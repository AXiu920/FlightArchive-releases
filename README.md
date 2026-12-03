# 航迹档案 · 发布与下载

适用《微软模拟飞行2024》的Windows 桌面端的个人飞行记录工具。

**这个仓库只用于发布安装包，不包含源码。** 源码仓库暂不公开。

## 安装

1. 在 Releases 页选择需要的版本，下载 x64 安装包。
2. 双击运行。
3. 按向导完成安装。

首次启动时如果系统缺少 WebView2 运行时，安装包会联网自动安装；也可以自行安装 Microsoft Edge WebView2 Evergreen Runtime。

### 系统要求

| 项 | 要求 |
| --- | --- |
| 系统 | Windows 10 / 11 **x64** |
| 界面运行时 | WebView2 Runtime（安装包会自动处理） |
| 模拟器 | MSFS 2024 + SimConnect，**仅「实时记录」需要** |

不装模拟器也能手工补录、导入 SimBrief 计划、看地图与统计。

## 校验

下载后建议核对 SHA-256。PowerShell：

```powershell
Get-ChildItem .\FlightArchive-***-x64-setup.exe | Get-FileHash -Algorithm SHA256
```

或 cmd（把文件名换成实际下载到的那个）：

```
certutil -hashfile 你的安装包文件名 SHA256
```

结果应与该版本 Release 附件里的 `FlightArchive-***-x64-setup.exe.sha256.txt` 一致。不一致就不要运行。

## 反馈

在本仓库提交 Issue，尽量附上：

- 应用版本（「设置 → 关于」里能看到）与 Windows 版本；
- 复现步骤，以及你期望的结果；
- 如果有 `%LOCALAPPDATA%\FlightArchive\crash.log`，一并贴上。

安装包的下载 / 校验问题也可以直接在对应 Release 下留言。

## 相关链接

- 官网：https://flight.42club.net
- 使用说明：https://doc.flight.42club.net

## 版权

© 42club.net 与 大连际盛网络科技文化有限公司

