# 4b. Modem ayarları: operatörün verdiği modem

Türkiye'de operatörlerin verdiği modemler (ZTE, Huawei, Zyxel, TP-Link, Sagemcom vb.) farklı arayüzlere sahiptir; menü adları modele ve yazılım sürümüne göre değişir. Aşağıdaki adımlar her modemde aynı mantıkla yapılır; menüyü bulamazsanız aşağıdaki **olası adlar** tablosuna bakın.

> Bu bölüm belirli bir modelde test edilmedi (bizim kurulum TP-Link Deco). Modelinizin kılavuzunda ilgili menüyü doğrulayın.

## 0. Modemin arayüzüne girmek

1. Modemin adresini bulun — bilgisayarınızın **varsayılan ağ geçidi**:

   **Bilgisayarda — macOS:**

   ```bash
   route -n get default | grep gateway
   ```

   **Bilgisayarda — Linux:**

   ```bash
   ip route | grep default
   ```

   **Bilgisayarda — Windows (PowerShell):**

   ```powershell
   (Get-NetRoute -DestinationPrefix 0.0.0.0/0).NextHop
   ```

   (ya da `ipconfig` → "Varsayılan Ağ Geçidi")

   Genelde `192.168.1.1`, `192.168.0.1` veya `192.168.2.1`'dir.
2. Tarayıcıda bu adresi açın.
3. Kullanıcı adı ve şifre çoğunlukla **modemin altındaki etikette** yazar. Değiştirdiyseniz kendi şifreniz; hatırlamıyorsanız operatörün müşteri hizmetleri ya da modem sıfırlama (sıfırlama bütün ayarları siler, internet bilgileri tekrar girilmelidir).

## 1. Pi'a sabit adres (DHCP rezervasyonu)

Pi'ın MAC adresini alın:

**Pi'da:**

```bash
cat /sys/class/net/eth0/address
```

Modemde DHCP ayarlarında bu MAC adresine Pi'ın şu anki IP'sini sabitleyin.

## 2. Port yönlendirme

Yeni kural: **UDP**, dış port `51820` → iç IP = Pi'ın adresi, iç port `51820`.

## Olası menü adları

| Ayar | Arayüzde görebileceğiniz adlar |
|---|---|
| Port yönlendirme | Port Yönlendirme, Port Forwarding, NAT, Sanal Sunucu, Virtual Server, Port Mapping, Uygulamalar, Applications, Güvenlik Duvarı → NAT |
| Sabit adres | DHCP Rezervasyonu, Statik DHCP, Static Lease, DHCP Binding, Adres Rezervasyonu, LAN → DHCP Sunucusu |
| WAN IP'yi görmek | Durum, Status, Device Info, İnternet, WAN Bilgisi |
| Köprü modu | Bridge Mode, Köprü, WAN bağlantı türü → Bridging |

## Kendi router'ınız (Deco vb.) operatör modeminin arkasındaysa

Bu durumda iki NAT üst üste olur (**çift NAT**). İki yol var:

1. **Önerilen:** Operatör modemini **köprü (bridge) moduna** alın; internet bağlantısını (PPPoE kullanıcı adı/şifresi) kendi router'ınız kurar. Sonra ayarları yalnız kendi router'ınızda yapın ([4a](04a-modem-deco.md)). Köprü modunu bazı operatörler müşteri hizmetlerinden açar.
2. Köprü olmuyorsa: operatör modeminde UDP 51820'yi **kendi router'ınızın** WAN adresine, kendi router'ınızda da Pi'a yönlendirin (iki kural).

Çift NAT nasıl anlaşılır: kendi router'ınızın gösterdiği WAN IP özel bir adrestir (`192.168.x`, `10.x`, `172.16–31.x`).

## CGNAT ve statik IP

Modemin WAN IP'si `100.64.x.x`–`100.127.x.x` aralığındaysa ya da <https://ifconfig.me>'deki IP'den farklıysa (ve araya kendi modeminiz girmiyorsa) operatör **CGNAT** kullanıyor demektir; port yönlendirme işe yaramaz. Operatörden **gerçek (public) IP** ya da **statik IP** isteyin. Bizim operatör değişikliğinden sonra tam olarak bu oldu; statik IP alınca tünel çalıştı. Ayrıntı: [sorun giderme](06-sorun-giderme.md#3-cgnat-dışarıdan-gelen-hiçbir-şey-eve-ulaşmıyor).

Sıradaki: [5. Dışarıdan test](05-test.md)
