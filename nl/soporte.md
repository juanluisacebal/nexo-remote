---
lang: nl
doc: soporte
title: "Ondersteuning voor Nexo Remote"
description: "Nexo Remote verbindt je Mac met externe servers en toont ze in de Finder."
---

# Ondersteuning voor Nexo Remote

Nexo Remote verbindt je Mac met externe servers en toont ze in de Finder.

## Contact

Schrijf naar **soporte@juanluisacebal.com**. Vermeld je macOS-versie, de versie van Nexo Remote, het type verbinding (SFTP, WebDAV, S3…) en de eventuele foutmelding. **Stuur nooit wachtwoorden of sleutels.**

## Aan de slag

1. Open Nexo Remote en klik op **+** om een verbinding aan te maken.
2. Kies het type en voer de server, de gebruikersnaam en het wachtwoord in (of importeer je SSH-sleutel).
3. Klik op **Test verbinding**.
4. Bewaar de verbinding en klik op **Voeg toe aan Finder**. Ze verschijnt in de navigatiekolom van de Finder, onder **Locaties**. Als de Finder de eerste keer de knop **Activeer** toont, klik je daarop.

## Veelgestelde vragen

### De verbinding verschijnt niet in de Finder.

Open **Systeeminstellingen → Algemeen → Inlogonderdelen en extensies** en controleer of de extensie van Nexo Remote is ingeschakeld.

### macOS vraagt toestemming voor toegang tot het lokale netwerk.

Sta dit toe als je server zich in je eigen netwerk bevindt (een NAS of een andere computer). Je kunt dit wijzigen in **Systeeminstellingen → Privacy en beveiliging → Lokaal netwerk**.

### Nexo Remote meldt dat de SSH-vingerafdruk van de server is gewijzigd.

Nexo Remote onthoudt de identiteit van elke SSH-server. Een wijziging kan komen door een herinstallatie van de server of door een aanval. Als je zeker weet dat de wijziging klopt, verwijder je de verbinding en maak je die opnieuw aan.

### Ik zie wijzigingen niet die elders op de server zijn gemaakt.

Nexo Remote controleert elke 2 minuten op wijzigingen. Klik in de app op **Ververs** om ze meteen te zien.

### Hoe wordt een SMB-, AFP- of NFS-map gekoppeld?

Nexo Remote geeft de map door aan macOS, dat die met de ingebouwde ondersteuning koppelt. Bij SMB-mappen vraagt macOS om het wachtwoord.

### Hoe open ik het externe bureaublad?

VNC wordt geopend met **Schermdeling** van macOS. Voor RDP is een client nodig, bijvoorbeeld Windows App van Microsoft. Als voor een bestandsserver een extern bureaublad is ingesteld, zie je **Open extern bureaublad** in het contextuele menu van de Finder.

### Waar zijn mijn wachtwoorden?

In de sleutelhanger van macOS. Nexo Remote gebruikt ze alleen om verbinding te maken met je servers. Zie het [Privacybeleid](privacidad.html).

## Bekende beperkingen

- FTP met TLS (FTPS) wordt nog niet ondersteund. Gebruik SFTP als je server dat toestaat.
- Amazon S3 en Cloudflare R2: maximaal 5 GB per bestand.
- AFP is alleen beschikbaar tot en met macOS 26. Apple heeft het in macOS 27 verwijderd.
- NFS is alleen beschikbaar op macOS 26 of nieuwer.
