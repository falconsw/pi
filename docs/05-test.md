# 5. Dışarıdan test

Evdeki Wi-Fi'dan test etmek yanıltıcıdır; telefon evden çıkmış gibi davranmalı.

1. Telefonda **Wi-Fi'ı kapatın**, mobil veri açık kalsın.
2. WireGuard uygulamasında `Ev` tünelini açın.
3. Pi'da bağlantıyı görün:

   **Pi'da:**

   ```bash
   pivpn -c
   # ya da
   sudo wg show
   ```

   `latest handshake: … seconds ago` ve artan `transfer` değerleri görüyorsanız tünel kuruldu.
4. Telefonda <https://ifconfig.me> açın: **evin IP adresi** görünmeli.
5. Wi-Fi'ı tekrar açıp aynı testi yapın (başka bir Wi-Fi, örn. iş yeri ya da kafe idealdir).

## Dizüstü bilgisayardan da bağlanmak (isteğe bağlı)

Pi'da bilgisayar için ayrı bir profil açın (`pivpn add` → örn. `laptop`), dosyayı bilgisayara alın:

**Bilgisayarda — macOS / Linux / Windows (PowerShell):**

```bash
scp pi@raspberrypi.local:~/configs/laptop.conf .
```

- **macOS:** App Store'dan **WireGuard** → *Dosyadan tünel içe aktar* → `laptop.conf`.
- **Windows:** <https://www.wireguard.com/install/> → WireGuard → *Import tunnel(s) from file* → `laptop.conf`.
- **Linux:** `sudo apt install wireguard` → `sudo cp laptop.conf /etc/wireguard/` → `sudo wg-quick up laptop` (kapatmak: `sudo wg-quick down laptop`).

Testi evin dışındaki bir ağdan (ör. telefondan paylaşılan internet) yapın; `curl -4 https://ifconfig.me` (Windows: `curl.exe -4 https://ifconfig.me`) evin IP'sini göstermeli. `.conf` dosyası gizli anahtar içerir; içe aktardıktan sonra silin.

El sıkışma görünmüyorsa: [sorun giderme](06-sorun-giderme.md).

## Ne zaman açık olsun?

iOS'ta tünelin ayarlarında **İsteğe Bağlı Etkinleştirme (On-Demand)** ile tüneli mobil veride ve belirli Wi-Fi'lar dışında otomatik açtırabilirsiniz; evin Wi-Fi'ını hariç tutun.

Sıradaki: [6. Sorun giderme](06-sorun-giderme.md)
