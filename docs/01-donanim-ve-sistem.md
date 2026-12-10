# 1. Donanım ve sistem

## Gerekenler

- **Raspberry Pi 4** veya **Pi 5** (Pi 3 de çalışır, daha yavaştır). Biz Pi 4 Model B, 8 GB kullandık; VPN için 1–2 GB RAM fazlasıyla yeter.
- **microSD kart**, en az 8 GB (biz 16 GB kullandık).
- Pi'ın **resmî güç adaptörü** (Pi 4: USB-C 5V/3A). Zayıf adaptör rastgele kopmalara yol açar.
- **Ethernet kablosu.** Pi'ı modeme kabloyla bağlayın; Wi-Fi'da da çalışır ama kablo daha kararlıdır ve rehberdeki ağ arabirimi adları (`eth0`) buna göre yazıldı.
- Kart okuyuculu bir bilgisayar (Mac, Windows veya Linux).
- Modemin yönetim paneline erişim (Deco uygulaması ya da operatör modeminin web arayüzü).

## Sistemi karta yazmak

1. Bilgisayara **Raspberry Pi Imager**'ı kurun: <https://www.raspberrypi.com/software/>
2. microSD kartı bilgisayara takın, Imager'ı açın.
3. **Cihaz:** Raspberry Pi 4 (ya da sizinki).
4. **İşletim sistemi:** *Raspberry Pi OS (other)* → **Raspberry Pi OS Lite (64-bit)**. Masaüstü gerekmez; Lite daha az kaynak harcar.
5. **Depolama:** microSD kartınız. (Yanlış diski seçmediğinizden emin olun; kart silinir.)
6. **Ayarları düzenle** (OS customisation) ekranında:
   - **Hostname:** `raspberrypi` (rehberde bu adı kullanıyoruz)
   - **Kullanıcı adı ve şifre:** örn. `pi` ve güçlü bir şifre. **Şifreyi bir yere not edin** — unutulursa karta erişip sıfırlamak gerekir (bizim başımıza geldi, bkz. [sorun giderme](06-sorun-giderme.md#şifreyi-unuttum)).
   - **Wi-Fi:** boş bırakın (kablo kullanacağız).
   - **Yerel ayarlar:** saat dilimi `Europe/Istanbul`, klavye `tr`.
   - **Hizmetler → SSH'yi etkinleştir.** Mümkünse *yalnız açık anahtar ile kimlik doğrulama* seçip bilgisayarınızın SSH açık anahtarını yapıştırın; olmazsa şifreyle giriş.
7. **Yaz**'a basın, bitince kartı çıkarın.

## İlk açılış ve bağlantı

1. Kartı Pi'a takın, ethernet kablosunu modeme bağlayın, güç verin. İlk açılış 1–2 dakika sürer.
2. Aynı ağdaki bilgisayardan bağlanın:

   ```bash
   ssh pi@raspberrypi.local
   ```

   `raspberrypi.local` bulunamazsa Pi'ın IP adresini modemin cihaz listesinden bulun (`ssh pi@192.168.x.y`).
3. Sistemi güncelleyin ve yeniden başlatın:

   ```bash
   sudo apt update && sudo apt full-upgrade -y
   sudo reboot
   ```

4. Pi'ın yerel IP adresini ve ağ arabirimini not edin (sonraki adımlarda lazım):

   ```bash
   ip -br addr
   ```

   Örnek çıktı: `eth0  UP  192.168.1.50/24` → arabirim `eth0`, adres `192.168.1.50`.

> **Önemli:** Bu adres şu an modemin DHCP'sinden geldi ve değişebilir. [Modem adımında](04a-modem-deco.md) bu adresi Pi'a **rezerve edeceğiz**; yapılmazsa bir gün port yönlendirme başka bir cihaza gider.

Sıradaki: [2. PiVPN ile WireGuard kurulumu](02-pivpn-kurulumu.md)
