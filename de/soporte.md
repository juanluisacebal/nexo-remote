---
lang: de
doc: soporte
title: "Nexo Remote-Support"
description: "Nexo Remote verbindet deinen Mac mit entfernten Servern und zeigt sie im Finder."
---

# Nexo Remote-Support

Nexo Remote verbindet deinen Mac mit entfernten Servern und zeigt sie im Finder.

## Kontakt

Schreib an **soporte@juanluisacebal.com**. Gib deine macOS-Version, die Version von Nexo Remote, die Art der Verbindung (SFTP, WebDAV, S3 …) und gegebenenfalls die Fehlermeldung an. **Sende niemals Passwörter oder Schlüssel.**

## Erste Schritte

1. Öffne Nexo Remote und klicke auf **+**, um eine Verbindung anzulegen.
2. Wähle den Typ und gib Server, Benutzername und Passwort ein (oder importiere deinen SSH-Schlüssel).
3. Klicke auf **Verbindung testen**.
4. Sichere die Verbindung und klicke auf **Zum Finder hinzufügen**. Sie erscheint in der Finder-Seitenleiste unter **Orte**. Wenn der Finder beim ersten Mal die Taste **Aktivieren** zeigt, klicke darauf.

## Häufige Fragen

### Die Verbindung erscheint nicht im Finder.

Öffne **Systemeinstellungen → Allgemein → Anmeldeobjekte & Erweiterungen** und prüfe, ob die Erweiterung von Nexo Remote aktiviert ist.

### macOS fragt nach der Erlaubnis für den Zugriff auf das lokale Netzwerk.

Erlaube ihn, wenn sich dein Server in deinem Netzwerk befindet (ein NAS oder ein anderer Computer). Du kannst das unter **Systemeinstellungen → Datenschutz & Sicherheit → Lokales Netzwerk** ändern.

### Nexo Remote meldet, dass sich der SSH-Fingerabdruck des Servers geändert hat.

Nexo Remote merkt sich die Identität jedes SSH-Servers. Eine Änderung kann an einer Neuinstallation des Servers oder an einem Angriff liegen. Wenn du sicher bist, dass die Änderung rechtmäßig ist, lösche die Verbindung und lege sie neu an.

### Ich sehe Änderungen nicht, die anderswo auf dem Server gemacht wurden.

Nexo Remote prüft alle 2 Minuten auf Änderungen. Um sie sofort zu sehen, klicke in der App auf **Aktualisieren**.

### Wie wird ein SMB-, AFP- oder NFS-Ordner eingebunden?

Nexo Remote übergibt ihn an macOS, das ihn mit der integrierten Unterstützung einbindet. Bei SMB-Ordnern fragt macOS nach dem Passwort.

### Wie öffne ich den Remotedesktop?

VNC öffnet sich mit der **Bildschirmfreigabe** von macOS. RDP benötigt einen Client, zum Beispiel Windows App von Microsoft. Wenn für einen Dateiserver ein Remotedesktop eingerichtet ist, erscheint **Remotedesktop öffnen** im Kontextmenü des Finders.

### Wo sind meine Passwörter?

Im Schlüsselbund von macOS. Nexo Remote verwendet sie nur, um sich mit deinen Servern zu verbinden. Siehe [Datenschutzerklärung](privacidad.html).

## Bekannte Einschränkungen

- FTP mit TLS (FTPS) wird noch nicht unterstützt. Verwende SFTP, wenn dein Server es erlaubt.
- Amazon S3 und Cloudflare R2: höchstens 5 GB pro Datei.
- AFP ist nur bis macOS 26 verfügbar. Apple hat es in macOS 27 entfernt.
- NFS ist nur unter macOS 26 oder neuer verfügbar.
