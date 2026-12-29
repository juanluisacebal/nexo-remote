---
lang: zh-Hant
doc: soporte
title: "Nexo Remote 支援"
description: "Nexo Remote 將 Mac 連接到遠端伺服器，並在 Finder 中顯示。"
---

# Nexo Remote 支援

Nexo Remote 將 Mac 連接到遠端伺服器，並在 Finder 中顯示。

## 聯絡方式

請寄信至 **soporte@juanluisacebal.com**。請註明 macOS 版本、Nexo Remote 版本、連線類型（SFTP、WebDAV、S3 等）以及錯誤訊息（如有）。**切勿傳送密碼或金鑰。**

## 開始使用

1. 打開 Nexo Remote，按一下 **+** 來建立連線。
2. 選擇類型，輸入伺服器、使用者名稱和密碼（或輸入 SSH 金鑰檔案）。
3. 按一下 **測試連線**。
4. 儲存連線並按一下 **加入 Finder**。連線會顯示在 Finder 側邊欄的 **位置** 區域。如果 Finder 第一次顯示 **啟用** 按鈕，請按一下。

## 常見問題

### 連線未顯示在 Finder 中。

打開 **系統設定 → 一般 → 登入項目與延伸功能**，檢查 Nexo Remote 延伸功能是否已啟用。

### macOS 要求取用區域網路的權限。

如果伺服器位於你的網路中（NAS 或其他電腦），請允許。你可以在 **系統設定 → 隱私權與安全性 → 區域網路** 中更改。

### Nexo Remote 表示伺服器的 SSH 指紋已變更。

Nexo Remote 會記住每部 SSH 伺服器的身分。發生變更可能是因為伺服器重新安裝，也可能是遭到攻擊。如果你確定變更是正當的，請刪除連線並重新建立。

### 看不到從其他地方對伺服器所做的更動。

Nexo Remote 每 2 分鐘檢查一次更動。若要立即查看，請在 App 中按一下 **重新整理**。

### SMB、AFP 或 NFS 檔案夾如何掛載？

Nexo Remote 會將其交給 macOS，由 macOS 使用內建支援來掛載。對於 SMB 檔案夾，macOS 會要求輸入密碼。

### 如何打開遠端桌面？

VNC 會使用 macOS 的 **螢幕共享** 打開。RDP 需要用戶端，例如 Microsoft 的 Windows App。如果檔案伺服器設定了遠端桌面，Finder 的快速選單中會顯示 **打開遠端桌面**。

### 我的密碼儲存在哪裡？

儲存在 macOS 鑰匙圈中。Nexo Remote 只會用來連接你的伺服器。請參閱[隱私權政策](privacidad.html)。

## 已知限制

- 尚不支援使用 TLS 的 FTP（FTPS）。如果伺服器允許，請使用 SFTP。
- Amazon S3 和 Cloudflare R2：每個檔案最大 5 GB。
- AFP 僅適用於 macOS 26 和較早版本。Apple 已在 macOS 27 中將其移除。
- NFS 僅適用於 macOS 26 或以上版本。
