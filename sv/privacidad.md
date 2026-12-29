---
lang: sv
doc: privacidad
title: "Integritetspolicy för Nexo Remote"
description: "Nexo Remote samlar inte in, skickar inte och säljer inte några av dina uppgifter."
---

# Integritetspolicy för Nexo Remote

*Senast uppdaterad: 29 december 2026*

Nexo Remote är en macOS-app som ansluter din Mac till servrar som du ställer in (SFTP, FTP, WebDAV, Amazon S3 eller kompatibla, Cloudflare R2, SMB, AFP, NFS, VNC och RDP) och visar dem i Finder.

## Sammanfattning

**Nexo Remote samlar inte in, skickar inte och säljer inte några av dina uppgifter.** Appen har inga användarkonton, ingen analys, ingen reklam, ingen spårning och inga egna servrar. Allt du ställer in stannar på din Mac.

## Vad Nexo Remote sparar och var

Allt sparas **bara på din Mac**:

| Uppgift | Var | Varför |
|---|---|---|
| Lista med anslutningar (namn, typ, server, port, användarnamn, sökväg) | Appens skyddade behållare | För att komma ihåg dina anslutningar |
| Lösenord, privata SSH-nycklar och hemliga nycklar för S3 och R2 | Nyckelringen i macOS, krypterad av systemet | För att ansluta utan att fråga efter lösenordet varje gång |
| SSH-servrarnas fingeravtryck | Appens skyddade behållare | För att varna dig om en servers identitet ändras |
| Lokala kopior av filer som du öppnar | Mapp som macOS hanterar åt Finder | För att du ska kunna öppna och redigera dem |

Du kan när som helst radera en anslutning i appen, och då raderas även dess hemligheter från nyckelringen. Om du avinstallerar Nexo Remote tar macOS bort behållaren.

## Vad Nexo Remote ansluter till

Nexo Remote ansluter **bara** till servrar som du lägger till, och bara för att lista, hämta, överföra, flytta eller radera filer när du (eller Finder åt dig) begär det. Servrarna tillhör dig eller de leverantörer du väljer, och deras egna integritetspolicyer gäller.

Nexo Remote ansluter inte till någon server som tillhör utvecklaren eller tredje part. Köpet ”Nexo Remote Fullversion” hanteras av Apples App Store: Nexo Remote frågar bara macOS om det här Apple-kontot har köpet, och utvecklaren får varken dina betalningsuppgifter eller din identitet (bara de sammanställda försäljningssiffror som Apple ger alla utvecklare).

För fjärrskrivbord öppnar Nexo Remote **Skärmdelning** i macOS eller den RDP-klient du har installerat, som har egna policyer.

## Lokalt nätverk

macOS kan be om tillåtelse för att Nexo Remote ska få komma åt det lokala nätverket. Det används bara för att ansluta till servrar i ditt nätverk (NAS, andra datorer) som du ställer in.

## Barn

Nexo Remote riktar sig inte till barn och samlar inte in uppgifter från någon.

## Ändringar

Om policyn ändras publiceras den här med ett nytt uppdateringsdatum.

## Kontakt

Frågor om integritet: **soporte@juanluisacebal.com**.
