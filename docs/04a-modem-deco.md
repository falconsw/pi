# 4a. Modem ayarları: TP-Link Deco

Deco'nun **ana router** olarak (Router modu) çalışması gerekir. Deco **Access Point (AP) modundaysa** adres rezervasyonu ve port yönlendirme menüleri kullanılamaz; o durumda ayarları önündeki operatör modeminde yapın ([4b](04b-modem-operator.md)). ([TP-Link SSS 1842](https://www.tp-link.com/us/support/faq/1842))

Bizim kurulum: Deco X10, yazılım 1.5.0, operatör modemi yok (Deco internete doğrudan bağlı).

## 1. Pi'a sabit adres (Adres Rezervasyonu)

**Deco uygulaması → Daha Fazla (More) → Gelişmiş (Advanced) → Adres Rezervasyonu (Address Reservation) → +**

1. Cihaz listesinden `raspberrypi`'yi seçin. Listede adını göremezseniz MAC adresine bakın; Pi'da şu komutla öğrenilir:

   **Pi'da:**

   ```bash
   cat /sys/class/net/eth0/address
   ```

2. IP olarak Pi'ın şu anki adresini girin (örn. `192.168.1.50`).
3. Kaydedin.

Neden şart: Rezervasyon yoksa Pi bir süre kapalı kaldığında modem onun adresini başka bir cihaza verebilir. Bizde tam olarak bu oldu: port yönlendirmesi `.50`'yi gösteriyordu ve o adres bir akıllı prize verilmişti. ([TP-Link SSS 1795](https://www.tp-link.com/us/support/faq/1795))

## 2. Port yönlendirme (NAT Forwarding)

**Deco uygulaması → Daha Fazla → Gelişmiş → NAT Yönlendirme (NAT Forwarding) → Port Yönlendirme (Port Forwarding) → +**

| Alan | Değer |
|---|---|
| Servis adı | `WireGuard` |
| Dahili IP (Internal IP) | `raspberrypi` (bağlı cihazlardan seçilir) |
| Protokol | **UDP** (TCP değil) |
| Harici port | `51820` |
| Dahili port | `51820` |

Kaydedin. ([TP-Link SSS 1797](https://www.tp-link.com/us/support/faq/1797))

## 3. Deco'nun WAN IP'sini kontrol edin

**Daha Fazla → İnternet Bağlantısı (Internet Connection) → IPv4**

Burada yazan IP, evin internete çıktığı IP ile **aynı olmalı**. Evin IP'sini öğrenmek için telefonda ya da bilgisayarda <https://ifconfig.me> sayfasını açın veya:

**Bilgisayarda — macOS / Linux:**

```bash
curl -4 https://ifconfig.me ; echo
```

**Bilgisayarda — Windows (PowerShell):**

```powershell
curl.exe -4 https://ifconfig.me
```
 Farklıysa (özellikle `100.64.x.x`–`100.127.x.x`, `10.x`, `172.16–31.x`, `192.168.x` ile başlıyorsa) Deco'nun önünde başka bir NAT var: ya bir operatör modemi ya da operatörün CGNAT'ı. Bkz. [sorun giderme](06-sorun-giderme.md#3-cgnat-dışarıdan-gelen-hiçbir-şey-eve-ulaşmıyor).

## (İsteğe bağlı) Dinamik DNS

Evin IP'si sabit değilse: **Daha Fazla → Gelişmiş → DDNS** → TP-Link DDNS → ücretsiz `ad.tplinkdns.com` adresi alın (TP-Link ID gerekir). Sonra bu adresi PiVPN'in `pivpnHOST` değerine ve telefon profilinin `Endpoint` satırına yazın. DDNS de ancak WAN IP gerçek (CGNAT değil) ise işe yarar. ([TP-Link SSS 3481](https://www.tp-link.com/us/support/faq/3481), [SSS 3649](https://www.tp-link.com/us/support/faq/3649))

Sıradaki: [5. Dışarıdan test](05-test.md)
