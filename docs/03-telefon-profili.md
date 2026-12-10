# 3. Telefon profili ve karekod

Her cihaz (telefon, dizüstü) için ayrı bir **profil** açılır. Profil; cihazın kendi anahtar çiftini, sunucunun açık anahtarını, ek bir ortak gizli anahtarı (preshared key) ve evin adresini içerir.

## Profil oluşturmak

**Pi'da:**

```bash
pivpn add
```

İsim sorulunca cihazı tanıtan bir ad yazın, örn. `iphone`. PiVPN:

- telefon için anahtar çiftini ve preshared key'i üretir (`/etc/wireguard/keys/`),
- sunucu ayarına (`/etc/wireguard/wg0.conf`) bu cihazı ekler,
- cihaz ayar dosyasını yazar: `~/configs/iphone.conf`.

Örnek cihaz ayarı (anahtarlar gizlendi):

```ini
[Interface]
PrivateKey = <telefonun gizli anahtarı>
Address = 10.6.0.2/24
DNS = 1.1.1.1, 1.0.0.1

[Peer]
PublicKey = <sunucunun açık anahtarı>
PresharedKey = <ortak gizli anahtar>
Endpoint = <evin genel IP'si>:51820
AllowedIPs = 0.0.0.0/0
```

## Karekodu göstermek

**Pi'da:**

```bash
pivpn -qr iphone
```

Terminalde bir karekod çıkar. Terminal penceresini karekod tamamen görünecek kadar büyütün; karekod bozuk görünürse yazı boyutunu küçültün.

- **macOS:** Terminal veya iTerm2 sorunsuz gösterir.
- **Linux:** her modern terminal gösterir.
- **Windows:** **Windows Terminal** kullanın (eski `cmd` penceresi karekodu bozabilir).

## iPhone'a eklemek

1. App Store'dan **WireGuard** uygulamasını kurun (WireGuard LLC, iOS 15+).
2. Uygulamada **+** → **QR koddan oluştur**.
3. Kamerayı terminaldeki karekoda tutun.
4. Tünele bir ad verin, örn. `Ev`.
5. iOS "VPN yapılandırması eklemek istiyor" diye sorar → **İzin Ver**.

Android'de de aynı: Play Store'dan **WireGuard** → **+** → **QR kodu tara**.

> Karekod, telefonun gizli anahtarını içerir. **Ekran görüntüsünü almayın, kimseyle paylaşmayın.** Telefon eklendikten sonra karekoda bir daha gerek yok; yeni cihaz için yeni profil açın.

## Faydalı komutlar

**Pi'da:**

```bash
pivpn -l          # profilleri listele
pivpn -c          # bağlı cihazlar, son el sıkışma, aktarılan veri
pivpn -r iphone   # profili sil (kaybolan telefon, sızan anahtar)
pivpn -off iphone # profili geçici kapat / -on ile aç
```

Sıradaki: Modem ayarları → [TP-Link Deco](04a-modem-deco.md) veya [operatörün modemi](04b-modem-operator.md)
