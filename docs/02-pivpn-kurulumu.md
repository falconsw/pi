# 2. PiVPN ile WireGuard kurulumu

[PiVPN](https://pivpn.io), WireGuard'ı Raspberry Pi'a birkaç soruyla kuran açık kaynak bir betiktir: paketleri yükler, anahtarları üretir, sunucu ayarını yazar, IP yönlendirmeyi ve güvenlik duvarı kurallarını ekler, servisi her açılışta başlayacak şekilde etkinleştirir.

## Kurulum

Pi'a SSH ile bağlıyken:

**Pi'da:**

```bash
curl -L https://install.pivpn.io | bash
```

İnternetten indirilen bir betiği doğrudan çalıştırmak istemezseniz önce indirip okuyun:

**Pi'da:**

```bash
curl -L https://install.pivpn.io -o pivpn-install.sh
less pivpn-install.sh
bash pivpn-install.sh
```

## Sihirbazın soruları ve verdiğimiz cevaplar

Sihirbaz metin tabanlı pencerelerle ilerler (ok tuşları + boşluk ile seçim, Enter ile onay). Sorular sürüme göre biraz değişebilir; bizim kurulumdaki cevaplar:

| Soru | Cevabımız | Not |
|---|---|---|
| Sabit IP / DHCP rezervasyonu | "Evet, bu adres DHCP'de rezerve" | Rezervasyonu [modem adımında](04a-modem-deco.md) gerçekten yapmayı unutmayın. Sihirbaz bunu kontrol etmez. |
| Kullanıcı | `pi` (kendi kullanıcınız) | Telefon profilleri bu kullanıcının `~/configs` klasörüne yazılır. |
| VPN türü | **WireGuard** | OpenVPN'e göre daha hızlı ve sade. |
| Port | `51820` (UDP) | Varsayılan. Değiştirirseniz modemde de aynısını yazın. |
| DNS sağlayıcısı | Cloudflare (`1.1.1.1`, `1.0.0.1`) | Telefon tünel açıkken bu DNS'i kullanır. |
| Genel IP mi alan adı mı | Genel IP (statik IP'miz var) | IP'niz değişiyorsa dinamik DNS alan adı girin, bkz. [sorun giderme](06-sorun-giderme.md#2-operatör-değişti-evin-ipsi-değişti). |
| Otomatik güvenlik güncellemeleri | **Evet** | `unattended-upgrades` kurulur. |
| Yeniden başlat | Evet | |

Bizim kurulumda sihirbazın yazdığı ayarlar (`/etc/pivpn/wireguard/setupVars.conf`, özet):

```ini
VPN=wireguard
pivpnPROTO=udp
pivpnPORT=51820
pivpnDNS1=1.1.1.1
pivpnDNS2=1.0.0.1
pivpnNET=10.6.0.0      # VPN içi ağ (sizde farklı olabilir)
subnetClass=24
ALLOWED_IPS="0.0.0.0/0"    # telefonun bütün trafiği tünelden geçer
pivpnMTU=1420
pivpnenableipv6=0
IPv4dev=eth0
UNATTUPG=1
pivpnHOST=<evin genel IP'si>
```

## Kurulumu kontrol etmek

**Pi'da:**

```bash
sudo systemctl is-enabled wg-quick@wg0   # enabled
sudo systemctl is-active wg-quick@wg0    # active
sudo wg show                             # interface: wg0, listening port: 51820
sysctl net.ipv4.ip_forward               # = 1
sudo iptables -t nat -S POSTROUTING      # VPN ağı için bir MASQUERADE kuralı olmalı
```

Son komutta VPN ağınızı (`-s 10.x.x.0/24 -o eth0 -j MASQUERADE`) görmüyorsanız telefon bağlanır ama internete çıkamaz. Çözüm [sorun giderme](06-sorun-giderme.md#tünel-açılıyor-ama-internet-yok) bölümünde.

Sıradaki: [3. Telefon profili ve karekod](03-telefon-profili.md)
