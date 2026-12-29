---
lang: pl
doc: privacidad
title: "Polityka prywatności Nexo Remote"
description: "Nexo Remote nie zbiera, nie przesyła i nie sprzedaje żadnych Twoich danych."
---

# Polityka prywatności Nexo Remote

*Ostatnia aktualizacja: 29 grudnia 2026*

Nexo Remote to aplikacja na macOS, która łączy Maca ze skonfigurowanymi przez Ciebie serwerami (SFTP, FTP, WebDAV, Amazon S3 lub zgodne, Cloudflare R2, SMB, AFP, NFS, VNC i RDP) i pokazuje je w Finderze.

## Podsumowanie

**Nexo Remote nie zbiera, nie przesyła i nie sprzedaje żadnych Twoich danych.** Nie ma kont użytkowników, analityki, reklam, śledzenia ani własnych serwerów. Wszystko, co konfigurujesz, zostaje na Twoim Macu.

## Co i gdzie przechowuje Nexo Remote

Wszystko jest przechowywane **tylko na Twoim Macu**:

| Dane | Gdzie | Po co |
|---|---|---|
| Lista połączeń (nazwa, typ, serwer, port, nazwa użytkownika, ścieżka) | Chroniony kontener aplikacji | Aby pamiętać Twoje połączenia |
| Hasła, klucze prywatne SSH oraz tajne klucze S3 i R2 | Pęk kluczy macOS, szyfrowany przez system | Aby łączyć się bez pytania o hasło za każdym razem |
| Odciski serwerów SSH | Chroniony kontener aplikacji | Aby ostrzec Cię, gdy tożsamość serwera się zmieni |
| Lokalne kopie otwieranych plików | Folder zarządzany przez macOS na potrzeby Findera | Aby można było je otwierać i edytować |

Połączenie możesz usunąć w aplikacji w dowolnej chwili; jego tajne dane są wtedy usuwane również z pęku kluczy. Po odinstalowaniu Nexo Remote macOS usuwa jego kontener.

## Z czym łączy się Nexo Remote

Nexo Remote łączy się **tylko** z serwerami, które dodasz, i tylko po to, aby wyświetlać, pobierać, wysyłać, przenosić lub usuwać pliki, gdy Ty (lub Finder w Twoim imieniu) o to poprosisz. Te serwery należą do Ciebie lub do wybranych przez Ciebie dostawców i podlegają ich własnym politykom prywatności.

Nexo Remote nie łączy się z żadnym serwerem dewelopera ani osób trzecich. Zakup „Nexo Remote – pełna wersja” obsługuje App Store firmy Apple: Nexo Remote pyta jedynie macOS, czy to Konto Apple go posiada, a deweloper nie otrzymuje Twoich danych płatniczych ani tożsamości (tylko zbiorcze dane o sprzedaży, które Apple przekazuje wszystkim deweloperom).

W przypadku zdalnego pulpitu Nexo Remote otwiera aplikację **Udostępnianie ekranu** w macOS lub zainstalowanego klienta RDP, które mają własne zasady.

## Sieć lokalna

macOS może poprosić o zgodę na dostęp Nexo Remote do sieci lokalnej. Służy on tylko do łączenia się ze skonfigurowanymi przez Ciebie serwerami w Twojej sieci (NAS, inne komputery).

## Dzieci

Nexo Remote nie jest skierowana do dzieci i nie zbiera danych od nikogo.

## Zmiany

Jeśli ta polityka się zmieni, zostanie opublikowana tutaj z nową datą aktualizacji.

## Kontakt

Pytania dotyczące prywatności: **soporte@juanluisacebal.com**.
