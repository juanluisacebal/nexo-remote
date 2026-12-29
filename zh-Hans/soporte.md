---
lang: zh-Hans
doc: soporte
title: "Nexo Remote 支持"
description: "Nexo Remote 将 Mac 连接到远程服务器，并在“访达”中显示。"
---

# Nexo Remote 支持

Nexo Remote 将 Mac 连接到远程服务器，并在“访达”中显示。

## 联系方式

请发送邮件至 **soporte@juanluisacebal.com**。请注明 macOS 版本、Nexo Remote 版本、连接类型（SFTP、WebDAV、S3 等）以及错误信息（如有）。**切勿发送密码或密钥。**

## 开始使用

1. 打开 Nexo Remote，点按 **+** 创建连接。
2. 选择类型，输入服务器、用户名和密码（或导入 SSH 密钥）。
3. 点按 **测试连接**。
4. 存储连接并点按 **添加到“访达”**。连接会显示在“访达”边栏的 **位置** 部分。如果“访达”首次显示 **访达** 按钮，请点按它。

## 常见问题

### 连接未显示在“访达”中。

打开 **系统设置 → 通用 → 登录项与扩展**，检查 Nexo Remote 扩展是否已启用。

### macOS 请求访问本地网络的权限。

如果服务器位于你的网络中（NAS 或其他电脑），请允许。你可以在 **系统设置 → 隐私与安全 → 本地网络** 中更改。

### Nexo Remote 提示服务器的 SSH 指纹已更改。

Nexo Remote 会记住每台 SSH 服务器的身份。发生更改可能是因为服务器重新安装，也可能是遭到攻击。如果你确定更改是正当的，请删除该连接并重新创建。

### 看不到从其他地方对服务器所做的更改。

Nexo Remote 每 2 分钟检查一次更改。若要立即查看，请在 App 中点按 **刷新**。

### SMB、AFP 或 NFS 文件夹如何装载？

Nexo Remote 将其交给 macOS，由 macOS 使用内建支持装载。对于 SMB 文件夹，macOS 会要求输入密码。

### 如何打开远程桌面？

VNC 使用 macOS 的 **屏幕共享** 打开。RDP 需要客户端，例如 Microsoft 的 Windows App。如果文件服务器设置了远程桌面，“访达”的快捷菜单中会显示 **打开远程桌面**。

### 我的密码存储在哪里？

存储在 macOS 钥匙串中。Nexo Remote 仅用其连接你的服务器。请参阅[隐私政策](privacidad.html)。

## 已知限制

- 尚不支持使用 TLS 的 FTP（FTPS）。如果服务器允许，请使用 SFTP。
- Amazon S3 和 Cloudflare R2：每个文件最大 5 GB。
- AFP 仅在 macOS 26 及更早版本中可用。Apple 已在 macOS 27 中将其移除。
- NFS 仅在 macOS 26 或更高版本中可用。
