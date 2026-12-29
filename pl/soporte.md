---
lang: pl
doc: soporte
title: "Wsparcie Nexo Remote"
description: "Nexo Remote łączy Maca ze zdalnymi serwerami i pokazuje je w Finderze."
---

# Wsparcie Nexo Remote

Nexo Remote łączy Maca ze zdalnymi serwerami i pokazuje je w Finderze.

## Kontakt

Napisz na adres **soporte@juanluisacebal.com**. Podaj wersję macOS, wersję Nexo Remote, typ połączenia (SFTP, WebDAV, S3…) oraz komunikat o błędzie, jeśli się pojawił. **Nigdy nie wysyłaj haseł ani kluczy.**

## Pierwsze kroki

1. Otwórz Nexo Remote i kliknij **+**, aby utworzyć połączenie.
2. Wybierz typ i wpisz serwer, nazwę użytkownika oraz hasło (lub zaimportuj swój klucz SSH).
3. Kliknij **Testuj połączenie**.
4. Zachowaj połączenie i kliknij **Dodaj do Findera**. Pojawi się na pasku bocznym Findera, w sekcji **Miejsca**. Jeśli za pierwszym razem Finder pokaże przycisk **Włącz**, kliknij go.

## Częste pytania

### Połączenie nie pojawia się w Finderze.

Otwórz **Ustawienia systemowe → Ogólne → Rzeczy i rozszerzenia otwierane podczas logowania** i sprawdź, czy rozszerzenie Nexo Remote jest włączone.

### macOS prosi o zgodę na dostęp do sieci lokalnej.

Zezwól, jeśli serwer znajduje się w Twojej sieci (NAS lub inny komputer). Możesz to zmienić w **Ustawienia systemowe → Prywatność i ochrona → Sieć lokalna**.

### Nexo Remote informuje, że odcisk SSH serwera zmienił się.

Nexo Remote zapamiętuje tożsamość każdego serwera SSH. Zmiana może wynikać z ponownej instalacji serwera lub z ataku. Jeśli masz pewność, że zmiana jest prawidłowa, usuń połączenie i utwórz je ponownie.

### Nie widzę zmian wprowadzonych na serwerze z innego miejsca.

Nexo Remote sprawdza zmiany co 2 minuty. Aby zobaczyć je od razu, kliknij **Odśwież** w aplikacji.

### Jak montowany jest folder SMB, AFP lub NFS?

Nexo Remote przekazuje go do macOS, który montuje go za pomocą wbudowanej obsługi. W przypadku folderów SMB macOS prosi o hasło.

### Jak otworzyć zdalny pulpit?

VNC otwiera się w aplikacji **Udostępnianie ekranu** w macOS. RDP wymaga klienta, na przykład Windows App firmy Microsoft. Jeśli serwer plików ma skonfigurowany zdalny pulpit, w menu podręcznym Findera zobaczysz **Otwórz zdalny pulpit**.

### Gdzie są moje hasła?

W pęku kluczy macOS. Nexo Remote używa ich tylko do łączenia się z Twoimi serwerami. Zobacz: [Polityka prywatności](privacidad.html).

## Znane ograniczenia

- FTP z TLS (FTPS) nie jest jeszcze obsługiwany. Użyj SFTP, jeśli serwer na to pozwala.
- Amazon S3 i Cloudflare R2: maksymalnie 5 GB na plik.
- AFP jest dostępny tylko do macOS 26 włącznie. Firma Apple usunęła go w macOS 27.
- NFS jest dostępny tylko w macOS 26 lub nowszym.
