# Raspberry Pi + WireGuard: dışarıdan eve şifreli tünel

Evdeki bir Raspberry Pi'a **PiVPN** ile **WireGuard** VPN sunucusu kurup telefondan eve bağlanmanın adım adım rehberi. Tünel açıkken telefonun bütün trafiği önce eve gider ve internete **evin IP adresiyle** çıkar. Böylece yalnız ev IP'sine açık sistemlere dışarıdan da girebilirsiniz; kafe Wi-Fi'ı gibi ağlar yalnız şifreli paket görür.

> SkillHane'deki "Cebindeki Ev İnterneti" videolarının (Part 1: ne işe yarar, Part 2: kurulum) yazılı rehberidir. Buradaki her adım aşağıdaki kurulumda gerçekten yapıldı ve test edildi.

## Bu rehberin test edildiği kurulum

| Parça | Kullanılan |
|---|---|
| Bilgisayar | Raspberry Pi 4 Model B (Rev 1.4), 8 GB RAM |
| Kart | 16 GB microSD |
| Ağ bağlantısı | Ethernet kablosu (Wi-Fi değil) |
| İşletim sistemi | Raspberry Pi OS Lite 64-bit, imaj `2025-05-13` (Debian 12 "bookworm"), çekirdek `6.12.25+rpt-rpi-v8` |
| VPN kurulum aracı | PiVPN (`master`, commit `8cb0a4e`, 23 Nisan 2025) |
| WireGuard | `wireguard-tools 1.0.20210914` (WireGuard çekirdeğin içinde) |
| Diğer paketler | `qrencode 4.1.1`, `iptables 1.8.9`, `iptables-persistent 1.0.20`, `unattended-upgrades 2.9.1` |
| Modem / router | TP-Link **Deco X10**, yazılım 1.5.0 (ana router olarak) |
| İnternet | TurkNet fiber, **statik IP** |
| Telefon | iPhone 16 Pro Max, iOS 27.2.1, WireGuard uygulaması 1.0.16 |

Aralık 2026 itibarıyla güncel sürümler: Raspberry Pi Imager 2.0.12, Raspberry Pi OS Lite 64-bit `2026-12-10` (Debian 13 "trixie"), PiVPN v4.11.2, WireGuard iOS 1.0.16 (iOS 15+), WireGuard Android 1.0.20260315. Rehber bookworm ile test edildi; trixie ile kuracaksanız PiVPN'in trixie desteğini [sürüm notlarından](https://github.com/PiVPN/PiVPN/releases) kontrol edin.

## Komutlar nerede çalışır?

Her komut bloğunun üstünde nerede çalıştırılacağı yazar:

- **Pi'da** — Pi'a SSH ile bağlıyken (Raspberry Pi OS, Linux). Komut her bilgisayardan bağlanınca aynıdır.
- **Bilgisayarda** — kendi bilgisayarınızda; **macOS** (Terminal), **Linux** (terminal) ve **Windows** (PowerShell, Windows 10/11) için ayrı ayrı verilir.

## Adımlar

1. [Donanım ve sistem](docs/01-donanim-ve-sistem.md) — Pi'ı hazırlama, sistemi karta yazma, ilk bağlantı
2. [PiVPN ile WireGuard kurulumu](docs/02-pivpn-kurulumu.md) — sihirbazın her sorusu ve verilen cevaplar
3. [Telefon profili ve karekod](docs/03-telefon-profili.md) — `pivpn add`, karekodla iPhone/Android'e ekleme
4. Modem ayarları — Pi'a sabit adres + UDP 51820 yönlendirme
   - [TP-Link Deco](docs/04a-modem-deco.md)
   - [Operatörün verdiği modem](docs/04b-modem-operator.md) (ZTE, Huawei, Zyxel, TP-Link vb.)
5. [Dışarıdan test](docs/05-test.md)
6. [Sorun giderme](docs/06-sorun-giderme.md) — başımıza gelen üç sorun ve çözümleri
7. [Güvenlik ve bakım](docs/07-guvenlik-ve-bakim.md)

## Başlamadan önce: bu kurulum sizde çalışır mı?

Bu yöntem **dışarıdan eve gelen bağlantıya** dayanır. Bunun için evinizin internete **gerçek (public) bir IP adresiyle** çıkması gerekir. Operatör sizi **CGNAT** arkasına koyduysa (adresi başka abonelerle paylaşıyorsanız) port yönlendirme işe yaramaz. Kontrolü [sorun giderme](docs/06-sorun-giderme.md#3-cgnat-dışarıdan-gelen-hiçbir-şey-eve-ulaşmıyor) bölümünde anlattık; kuruluma başlamadan bakmanızı öneririz.

Ayrıca "yalnız ev IP'sine izin ver" kısıtını kullanacaksanız evin IP'si **sabit (statik)** olmalı; değişen IP'de dinamik DNS ile eve yine ulaşılır ama izinli adresi sistemlerde güncellemeniz gerekir.

## Gizlilik notu

Bu depodaki bütün IP adresleri (yerel ağ ve VPN ağı dahil), anahtarlar ve kullanıcı adları örnektir; gerçek kurulumun değerleri yayımlanmaz. Kendi gizli anahtarlarınızı, `.conf` dosyalarınızı ve karekodlarınızı kimseyle paylaşmayın, ekran görüntüsünü almayın.

---

**English summary:** Step-by-step guide (in Turkish) to run a WireGuard VPN server on a Raspberry Pi with PiVPN, add an iPhone via QR code, forward UDP 51820 on a TP-Link Deco or an ISP router, test from mobile data, and troubleshoot the three real problems we hit: a lost DHCP reservation, a changed home IP after switching ISPs, and CGNAT.

## Lisans

[CC BY 4.0](LICENSE) — kaynak göstererek serbestçe kullanabilir, kopyalayabilir ve uyarlayabilirsiniz.
