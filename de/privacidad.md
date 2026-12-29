---
lang: de
doc: privacidad
title: "Datenschutzerklärung von Nexo Remote"
description: "Nexo Remote erfasst, überträgt und verkauft keine deiner Daten."
---

# Datenschutzerklärung von Nexo Remote

*Letzte Aktualisierung: 29. Dezember 2026*

Nexo Remote ist eine macOS-App, die deinen Mac mit den von dir eingerichteten Servern verbindet (SFTP, FTP, WebDAV, Amazon S3 oder kompatibel, Cloudflare R2, SMB, AFP, NFS, VNC und RDP) und sie im Finder zeigt.

## Zusammenfassung

**Nexo Remote erfasst, überträgt und verkauft keine deiner Daten.** Es gibt keine Benutzerkonten, keine Analyse, keine Werbung, kein Tracking und keine eigenen Server. Alles, was du einrichtest, bleibt auf deinem Mac.

## Was Nexo Remote speichert und wo

Alles wird **nur auf deinem Mac** gespeichert:

| Daten | Wo | Wozu |
|---|---|---|
| Liste der Verbindungen (Name, Typ, Server, Port, Benutzername, Pfad) | Geschützter Container der App | Um sich deine Verbindungen zu merken |
| Passwörter, private SSH-Schlüssel und geheime Schlüssel für S3 und R2 | Schlüsselbund von macOS, vom System verschlüsselt | Um sich zu verbinden, ohne jedes Mal nach dem Passwort zu fragen |
| Fingerabdrücke der SSH-Server | Geschützter Container der App | Um dich zu warnen, wenn sich die Identität eines Servers ändert |
| Lokale Kopien der Dateien, die du öffnest | Ordner, den macOS für den Finder verwaltet | Damit du sie öffnen und bearbeiten kannst |

Du kannst eine Verbindung jederzeit in der App löschen; dabei werden auch ihre Zugangsdaten aus dem Schlüsselbund gelöscht. Wenn du Nexo Remote deinstallierst, entfernt macOS den Container.

## Mit wem sich Nexo Remote verbindet

Nexo Remote verbindet sich **nur** mit den Servern, die du hinzufügst, und nur, um Dateien aufzulisten, zu laden, hochzuladen, zu bewegen oder zu löschen, wenn du (oder der Finder in deinem Namen) es anforderst. Diese Server gehören dir oder den von dir gewählten Anbietern, und es gelten deren eigene Datenschutzerklärungen.

Nexo Remote verbindet sich mit keinem Server des Entwicklers oder Dritter. Der Kauf „Nexo Remote Vollversion“ wird über den App Store von Apple abgewickelt: Nexo Remote fragt nur macOS, ob dieser Apple Account ihn besitzt. Der Entwickler erhält weder deine Zahlungsdaten noch deine Identität (nur die zusammengefassten Verkaufszahlen, die Apple allen Entwicklern gibt).

Für den Remotedesktop öffnet Nexo Remote die **Bildschirmfreigabe** von macOS oder den RDP-Client, den du installiert hast. Dafür gelten deren eigene Richtlinien.

## Lokales Netzwerk

macOS kann um Erlaubnis bitten, dass Nexo Remote auf das lokale Netzwerk zugreift. Der Zugriff dient nur der Verbindung mit den von dir eingerichteten Servern in deinem Netzwerk (NAS, andere Computer).

## Kinder

Nexo Remote richtet sich nicht an Kinder und erfasst von niemandem Daten.

## Änderungen

Wenn sich diese Erklärung ändert, wird sie hier mit einem neuen Aktualisierungsdatum veröffentlicht.

## Kontakt

Bei Fragen zum Datenschutz: **soporte@juanluisacebal.com**.
