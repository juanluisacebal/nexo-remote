---
lang: sv
doc: soporte
title: "Support för Nexo Remote"
description: "Nexo Remote ansluter din Mac till fjärrservrar och visar dem i Finder."
---

# Support för Nexo Remote

Nexo Remote ansluter din Mac till fjärrservrar och visar dem i Finder.

## Kontakt

Skriv till **soporte@juanluisacebal.com**. Ange din macOS-version, versionen av Nexo Remote, typen av anslutning (SFTP, WebDAV, S3…) och eventuellt felmeddelande. **Skicka aldrig lösenord eller nycklar.**

## Kom igång

1. Öppna Nexo Remote och klicka på **+** för att skapa en anslutning.
2. Välj typ och ange server, användarnamn och lösenord (eller importera din SSH-nyckel).
3. Klicka på **Testa anslutning**.
4. Spara anslutningen och klicka på **Lägg till i Finder**. Den visas i Finders sidofält under **Platser**. Om Finder visar knappen **Aktivera** första gången klickar du på den.

## Vanliga frågor

### Anslutningen visas inte i Finder.

Öppna **Systeminställningar → Allmänt → Startobjekt och tillägg** och kontrollera att tillägget för Nexo Remote är aktiverat.

### macOS ber om tillåtelse att komma åt det lokala nätverket.

Tillåt det om servern finns i ditt nätverk (en NAS eller en annan dator). Du kan ändra det i **Systeminställningar → Integritet och säkerhet → Lokalt nätverk**.

### Nexo Remote säger att serverns SSH-fingeravtryck har ändrats.

Nexo Remote kommer ihåg varje SSH-servers identitet. En ändring kan bero på att servern har installerats om eller på ett angrepp. Om du är säker på att ändringen är legitim raderar du anslutningen och skapar den igen.

### Jag ser inte ändringar som har gjorts på servern från ett annat ställe.

Nexo Remote söker efter ändringar varannan minut. Klicka på **Uppdatera** i appen om du vill se dem direkt.

### Hur ansluts en SMB-, AFP- eller NFS-mapp?

Nexo Remote lämnar över den till macOS, som ansluter den med sitt inbyggda stöd. För SMB-mappar frågar macOS efter lösenordet.

### Hur öppnar jag fjärrskrivbordet?

VNC öppnas med **Skärmdelning** i macOS. RDP kräver en klient, till exempel Windows App från Microsoft. Om ett fjärrskrivbord är inställt för en filserver visas **Öppna fjärrskrivbord** i Finders snabbmeny.

### Var finns mina lösenord?

I nyckelringen i macOS. Nexo Remote använder dem bara för att ansluta till dina servrar. Läs vår [Integritetspolicy](privacidad.html).

## Kända begränsningar

- FTP med TLS (FTPS) stöds inte ännu. Använd SFTP om servern tillåter det.
- Amazon S3 och Cloudflare R2: högst 5 GB per fil.
- AFP är bara tillgängligt till och med macOS 26. Apple tog bort det i macOS 27.
- NFS är bara tillgängligt på macOS 26 eller senare.
