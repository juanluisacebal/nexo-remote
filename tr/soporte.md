---
lang: tr
doc: soporte
title: "Nexo Remote Desteği"
description: "Nexo Remote, Mac’inizi uzak sunuculara bağlar ve onları Finder’da gösterir."
---

# Nexo Remote Desteği

Nexo Remote, Mac’inizi uzak sunuculara bağlar ve onları Finder’da gösterir.

## İletişim

**soporte@juanluisacebal.com** adresine yazın. macOS sürümünüzü, Nexo Remote sürümünü, bağlantı türünü (SFTP, WebDAV, S3…) ve varsa hata iletisini belirtin. **Asla parola veya anahtar göndermeyin.**

## İlk adımlar

1. Nexo Remote’u açın ve bağlantı oluşturmak için **+** düğmesini tıklayın.
2. Türü seçin; sunucuyu, kullanıcı adını ve parolayı girin (veya SSH anahtarınızı içe aktarın).
3. **Bağlantıyı Sına** düğmesini tıklayın.
4. Bağlantıyı kaydedin ve **Finder’a Ekle** düğmesini tıklayın. Bağlantı, Finder kenar çubuğunda **Konumlar** bölümünde görünür. Finder ilk seferde **Etkinleştir** düğmesini gösterirse onu tıklayın.

## Sık sorulan sorular

### Bağlantı Finder’da görünmüyor.

**Sistem Ayarları → Genel → Oturum Açma Öğeleri ve Genişletmeler** bölümünü açın ve Nexo Remote genişletmesinin etkin olduğunu denetleyin.

### macOS yerel ağa erişmek için izin istiyor.

Sunucunuz kendi ağınızdaysa (NAS veya başka bir bilgisayar) izin verin. Bunu **Sistem Ayarları → Gizlilik ve Güvenlik → Yerel Ağ** bölümünden değiştirebilirsiniz.

### Nexo Remote, sunucunun SSH parmak izinin değiştiğini söylüyor.

Nexo Remote her SSH sunucusunun kimliğini hatırlar. Değişiklik, sunucunun yeniden kurulmasından veya bir saldırıdan kaynaklanabilir. Değişikliğin meşru olduğundan eminseniz bağlantıyı silip yeniden oluşturun.

### Sunucuda başka bir yerden yapılan değişiklikleri görmüyorum.

Nexo Remote değişiklikleri 2 dakikada bir denetler. Hemen görmek için uygulamada **Yenile** düğmesini tıklayın.

### SMB, AFP veya NFS klasörü nasıl bağlanır?

Nexo Remote klasörü macOS’e iletir; macOS da onu yerleşik desteğiyle bağlar. SMB klasörlerinde macOS parolayı sorar.

### Uzak masaüstünü nasıl açarım?

VNC, macOS’teki **Ekran Paylaşma** ile açılır. RDP için bir istemci gerekir; örneğin Microsoft’un Windows App uygulaması. Bir dosya sunucusunda uzak masaüstü ayarlanmışsa Finder’ın kestirme menüsünde **Uzak Masaüstünü Aç** seçeneğini görürsünüz.

### Parolalarım nerede?

macOS anahtar zincirinde. Nexo Remote onları yalnızca sunucularınıza bağlanmak için kullanır. Bkz. [Gizlilik Politikası](privacidad.html).

## Bilinen sınırlamalar

- TLS ile FTP (FTPS) henüz desteklenmiyor. Sunucunuz izin veriyorsa SFTP kullanın.
- Amazon S3 ve Cloudflare R2: dosya başına en fazla 5 GB.
- AFP yalnızca macOS 26 ve önceki sürümlerde kullanılabilir. Apple, macOS 27’de kaldırdı.
- NFS yalnızca macOS 26 ve sonraki sürümlerde kullanılabilir.
