---
lang: it
doc: soporte
title: "Supporto di Nexo Remote"
description: "Nexo Remote collega il Mac a server remoti e li mostra nel Finder."
---

# Supporto di Nexo Remote

Nexo Remote collega il Mac a server remoti e li mostra nel Finder.

## Contatti

Scrivi a **soporte@juanluisacebal.com**. Indica la versione di macOS, la versione di Nexo Remote, il tipo di connessione (SFTP, WebDAV, S3…) e l’eventuale messaggio di errore. **Non inviare mai password o chiavi.**

## Primi passi

1. Apri Nexo Remote e fai clic su **+** per creare una connessione.
2. Scegli il tipo e inserisci il server, il nome utente e la password (oppure importa la tua chiave SSH).
3. Fai clic su **Prova connessione**.
4. Salva la connessione e fai clic su **Aggiungi al Finder**. Apparirà nella barra laterale del Finder, in **Posizioni**. Se la prima volta il Finder mostra il pulsante **Abilita**, fai clic su di esso.

## Domande frequenti

### La connessione non appare nel Finder.

Apri **Impostazioni di Sistema → Generali → Elementi login ed estensioni** e controlla che l’estensione di Nexo Remote sia attivata.

### macOS chiede il permesso di accedere alla rete locale.

Consentilo se il server si trova nella tua rete (un NAS o un altro computer). Puoi cambiarlo in **Impostazioni di Sistema → Privacy e sicurezza → Rete locale**.

### Nexo Remote dice che l’impronta SSH del server è cambiata.

Nexo Remote ricorda l’identità di ogni server SSH. Un cambiamento può dipendere da una reinstallazione del server o da un attacco. Se sei sicuro che il cambiamento sia legittimo, elimina la connessione e creala di nuovo.

### Non vedo le modifiche fatte sul server da un’altra parte.

Nexo Remote controlla le modifiche ogni 2 minuti. Per vederle subito, fai clic su **Aggiorna** nell’app.

### Come viene montata una cartella SMB, AFP o NFS?

Nexo Remote la passa a macOS, che la monta con il supporto integrato. Per le cartelle SMB, macOS ti chiede la password.

### Come apro il desktop remoto?

VNC si apre con **Condivisione schermo** di macOS. RDP richiede un client, per esempio Windows App di Microsoft. Se per un server di file è configurato un desktop remoto, vedrai **Apri desktop remoto** nel menu contestuale del Finder.

### Dove sono le mie password?

Nel portachiavi di macOS. Nexo Remote le usa solo per collegarsi ai tuoi server. Consulta l’[Informativa sulla privacy](privacidad.html).

## Limitazioni note

- FTP con TLS (FTPS) non è ancora supportato. Usa SFTP se il server lo consente.
- Amazon S3 e Cloudflare R2: massimo 5 GB per file.
- AFP è disponibile solo fino a macOS 26. Apple lo ha rimosso in macOS 27.
- NFS è disponibile solo su macOS 26 o versioni successive.
