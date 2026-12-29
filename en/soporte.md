---
lang: en
doc: soporte
title: "Nexo Remote Support"
description: "Nexo Remote connects your Mac to remote servers and shows them in Finder."
---

# Nexo Remote Support

Nexo Remote connects your Mac to remote servers and shows them in Finder.

## Contact

Write to **soporte@juanluisacebal.com**. Include your macOS version, the Nexo Remote version, the connection type (SFTP, WebDAV, S3…) and the error message, if any. **Never send passwords or keys.**

## Getting started

1. Open Nexo Remote and click **+** to create a connection.
2. Choose the type and enter the server, the user name and the password (or import your SSH key).
3. Click **Test Connection**.
4. Save the connection and click **Add to Finder**. It appears in the Finder sidebar, under **Locations**. If Finder shows an **Enable** button the first time, click it.

## Frequently asked questions

### The connection doesn’t appear in Finder.

Open **System Settings → General → Login Items & Extensions** and check that the Nexo Remote extension is turned on.

### macOS asks for permission to access the local network.

Allow it if your server is on your network (a NAS or another computer). You can change it in **System Settings → Privacy & Security → Local Network**.

### Nexo Remote says that the server’s SSH fingerprint has changed.

Nexo Remote remembers the identity of each SSH server. A change can mean that the server was reinstalled, or an attack. If you are sure that the change is legitimate, delete the connection and create it again.

### I don’t see changes made on the server from somewhere else.

Nexo Remote checks for changes every 2 minutes. To see them right away, click **Refresh** in the app.

### How is an SMB, AFP or NFS folder mounted?

Nexo Remote hands it to macOS, which mounts it with its built-in support. For SMB folders, macOS asks you for the password.

### How do I open the remote desktop?

VNC opens with macOS **Screen Sharing**. RDP needs a client, such as Microsoft’s Windows App. If a file server has a remote desktop set up, you will see **Open Remote Desktop** in the Finder shortcut menu.

### Where are my passwords?

In the macOS keychain. Nexo Remote only uses them to connect to your servers. See the [Privacy Policy](privacidad.html).

## Known limitations

- FTP over TLS (FTPS) is not supported yet. Use SFTP if your server allows it.
- Amazon S3 and Cloudflare R2: 5 GB maximum per file.
- AFP is only available up to macOS 26. Apple removed it in macOS 27.
- NFS is only available on macOS 26 or later.
