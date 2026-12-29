---
lang: en
doc: privacidad
title: "Nexo Remote Privacy Policy"
description: "Nexo Remote does not collect, transmit or sell any of your data."
---

# Nexo Remote Privacy Policy

*Last updated: December 29, 2026*

Nexo Remote is a macOS app that connects your Mac to servers that you set up (SFTP, FTP, WebDAV, Amazon S3 or compatible, Cloudflare R2, SMB, AFP, NFS, VNC and RDP) and shows them in Finder.

## Summary

**Nexo Remote does not collect, transmit or sell any of your data.** It has no user accounts, analytics, advertising, tracking or servers of its own. Everything you set up stays on your Mac.

## What Nexo Remote stores and where

Everything is stored **only on your Mac**:

| Data | Where | Why |
|---|---|---|
| List of connections (name, type, server, port, user name, path) | The app’s protected container | To remember your connections |
| Passwords, SSH private keys and S3 and R2 secret keys | macOS keychain, encrypted by the system | To connect without asking for the password every time |
| Fingerprints of SSH servers | The app’s protected container | To warn you if a server’s identity changes |
| Local copies of the files you open | A folder that macOS manages for Finder | So that you can open and edit them |

You can delete a connection from the app at any time, which also deletes its secrets from the keychain. If you uninstall Nexo Remote, macOS removes its container.

## Who Nexo Remote connects to

Nexo Remote connects **only** to the servers you add, and only to list, download, upload, move or delete files when you (or Finder on your behalf) request it. Those servers belong to you or to the providers you choose, and their own privacy policies apply.

Nexo Remote does not connect to any server run by the developer or by third parties. The “Nexo Remote Complete” purchase is handled by Apple’s App Store: Nexo Remote only asks macOS whether this Apple Account has it, and the developer does not receive your payment details or your identity (only the aggregate sales figures that Apple gives to all developers).

For remote desktops, Nexo Remote opens macOS **Screen Sharing** or the RDP client you have installed, which have their own policies.

## Local network

macOS may ask for permission for Nexo Remote to access the local network. It is used only to connect to the servers on your network (NAS, other computers) that you set up.

## Children

Nexo Remote is not directed at children and does not collect data from anyone.

## Changes

If this policy changes, it will be published here with a new update date.

## Contact

For any question about privacy: **soporte@juanluisacebal.com**.
