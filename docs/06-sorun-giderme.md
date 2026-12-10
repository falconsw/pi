# 6. Sorun giderme

Kurulum aylarca sorunsuz çalıştı; sonra bir gün telefon bağlanmadı. Sebep tek değil **üç** çıktı. Aşağıda hepsi, nasıl teşhis ettiğimiz ve çözümüyle.

## İlk teşhis: paket eve ulaşıyor mu?

Telefonda mobil veriyle tüneli açarken Pi'da dinleyin:

**Pi'da:**

```bash
sudo apt install -y tcpdump
sudo tcpdump -ni eth0 udp port 51820
```

- **Hiç satır gelmiyorsa:** paket eve ulaşmıyor → sorun modemde, IP'de ya da operatörde (aşağıda 1, 2, 3).
- **Satır geliyor ama `wg show`'da el sıkışma yoksa:** anahtar/profil sorunu → profili silip yeniden ekleyin (`pivpn -r`, `pivpn add`, `pivpn -qr`).
- **El sıkışma var ama internet yoksa:** [aşağıya](#tünel-açılıyor-ama-internet-yok) bakın.

## 1. Modem, Pi'ın adresini başka cihaza verdi

**Belirti:** Pi'ın IP'si değişmiş (`ip -br addr`), port yönlendirme eski adresi gösteriyor. Bizde Pi `.50` idi; bir süre kapalı kalınca modem `.50`'yi bir akıllı prize verdi, Pi `.52` aldı.

**Çözüm:** Pi'a adres rezervasyonu yapın ve port yönlendirmenin hedefini Pi'ın güncel adresine çevirin ([Deco](04a-modem-deco.md), [operatör modemi](04b-modem-operator.md)).

## 2. Operatör değişti, evin IP'si değişti

**Belirti:** Telefondaki profil eski IP'ye bağlanmaya çalışıyor. Kontrol:

**Pi'da:**

```bash
curl -4 https://ifconfig.me ; echo
grep Endpoint ~/configs/iphone.conf
```

İkisi farklıysa profil eski adreste kalmış.

**Çözüm:**

**Pi'da:**

```bash
# PiVPN'in bundan sonra açacağı profiller için
sudo nano /etc/pivpn/wireguard/setupVars.conf     # pivpnHOST=<yeni IP veya DDNS adı>
# mevcut profil
nano ~/configs/iphone.conf                        # Endpoint = <yeni IP>:51820
pivpn -qr iphone                                  # telefonda eski tüneli silip yeni karekodu okutun
```

IP'niz sık değişiyorsa IP yerine dinamik DNS adı kullanın ([Deco DDNS](04a-modem-deco.md#isteğe-bağlı-dinamik-dns)).

## 3. CGNAT: dışarıdan gelen hiçbir şey eve ulaşmıyor

**Belirti:** Modem ayarları doğru, IP doğru, ama `tcpdump` hiç paket görmüyor.

**Teşhis:**

1. Router'ın WAN IP'si ile <https://ifconfig.me>'nin gösterdiği IP farklı mı? Farklıysa ve araya kendi modeminiz girmiyorsa CGNAT.
2. WAN IP `100.64.0.0/10` (`100.64.x.x`–`100.127.x.x`) aralığında mı? Bu aralık CGNAT'a ayrılmıştır.
3. İnternete giden yolun ilk duraklarına bakın (Pi'dan ya da evdeki bilgisayardan):

   **Pi'da / Bilgisayarda — Linux:**

   ```bash
   sudo apt install -y traceroute
   traceroute -n -m 4 1.1.1.1
   ```

   **Bilgisayarda — macOS:**

   ```bash
   traceroute -n -m 4 1.1.1.1
   ```

   **Bilgisayarda — Windows (PowerShell):**

   ```powershell
   tracert -d -h 4 1.1.1.1
   ```

   Router'dan (1. durak) hemen sonra yine özel bir adres (`10.x`, `172.16–31.x`, `100.64–127.x`) görünüyorsa operatör sizi kendi NAT'ının arkasına koymuş olabilir.

Bizde operatör değiştikten sonra tam olarak bu tablo vardı: ilk duraktan sonra `172.17.x` ve `10.170.x`, Pi'a hiç paket gelmiyordu.

**Çözüm:** Operatörden **statik IP** (ya da en azından CGNAT dışı gerçek IP) isteyin. Biz TurkNet'ten statik IP aldık; IP'yi profile yazınca tünel hemen çalıştı.

**Operatörden IP alamıyorsanız:** port açmaya ihtiyaç duymayan bir çözüm kullanın — örn. [Tailscale](https://tailscale.com) (WireGuard tabanlı; Pi'ı "exit node" yaparsanız trafik yine evden çıkar) ya da dışarıda kiralık bir sunucu üzerinden köprü. Bu durumda evin dışarıya çıktığı IP başkalarıyla ortak olabileceği için "yalnız ev IP'sine izin ver" kısıtı güvenilir olmaz.

## Tünel açılıyor ama internet yok

El sıkışma var, ama telefonda sayfalar açılmıyor.

**Pi'da:**

```bash
sysctl net.ipv4.ip_forward               # 1 olmalı
sudo iptables -t nat -S POSTROUTING      # VPN ağınız için MASQUERADE olmalı
grep pivpnNET /etc/pivpn/wireguard/setupVars.conf
```

Bizde PiVPN birkaç kez yeniden kurulmuştu ve NAT kuralı **eski kurulumun ağını** (`10.7.0.0/24`) gösteriyordu; yeni ağ `10.6.0.0/24` idi. Düzeltme (kendi ağınızı ve arabiriminizi yazın):

**Pi'da:**

```bash
sudo sysctl -w net.ipv4.ip_forward=1
sudo iptables -t nat -A POSTROUTING -s 10.6.0.0/24 -o eth0 -j MASQUERADE
sudo apt install -y iptables-persistent
sudo netfilter-persistent save           # kurallar yeniden başlatmada kalsın
```

## Şifreyi unuttum

Pi'a SSH ile giremiyorsanız (şifre unutulmuş, SSH kapalı) karttan sıfırlayabilirsiniz; WireGuard ayarları silinmez.

1. Pi'ı kapatın, microSD'yi bilgisayara takın. Yalnız `bootfs` bölümü görünür:
   - **macOS:** Finder'da ve `/Volumes/bootfs` altında.
   - **Linux:** genelde `/media/<kullanıcı>/bootfs`.
   - **Windows:** yeni bir sürücü harfi olarak (`bootfs`). Windows diğer bölümü "biçimlendirilsin mi" diye sorabilir: **Hayır** deyin, biçimlendirirseniz Pi'daki her şey silinir.
2. `bootfs` içine `firstrun.sh` adında bir betik koyun; betik ilk kullanıcıya yeni şifre verir, SSH'yi açar ve kendini siler.

   Dosya **Linux satır sonlarıyla (LF)** kaydedilmeli; yoksa Pi betiği çalıştıramaz:
   - **macOS / Linux:** herhangi bir düz metin düzenleyici (`nano`, VS Code). macOS TextEdit'te *Biçim → Düz Metin Yap*.
   - **Windows:** Not Defteri yerine **VS Code** (sağ altta `CRLF` → `LF`) veya **Notepad++** (*Düzen → Satır Sonu Dönüştürme → Unix (LF)*).

   ```bash
   #!/bin/bash
   U=$(getent passwd 1000 | cut -d: -f1)
   echo "$U:YENI-SIFRE" | chpasswd
   systemctl enable ssh
   sed -i 's| systemd.run=.*||' /boot/firmware/cmdline.txt
   rm -f /boot/firmware/firstrun.sh
   exit 0
   ```

3. `bootfs/cmdline.txt` dosyasının **tek satırının sonuna**, boşlukla şunu ekleyin (dosya tek satır kalmalı, alt satıra geçmeyin):

   ```
   systemd.run=/boot/firmware/firstrun.sh systemd.run_success_action=reboot systemd.unit=kernel-command-line.target
   ```

4. Kartı bilgisayardan güvenli çıkarın (macOS: Finder'da ⏏, Windows: *Donanımı Güvenle Kaldır*, Linux: `umount`), Pi'a takın. Pi betiği bir kez çalıştırıp yeniden başlar; artık yeni şifreyle `ssh <kullanıcı>@raspberrypi.local` ile girebilirsiniz (macOS / Linux / Windows PowerShell'de aynı komut). Girince `passwd` ile şifreyi değiştirin.

Bu, Raspberry Pi Imager'ın ilk açılış ayarlarında kullandığı yöntemin aynısıdır.

## Hata ayıklama aracı

**Pi'da:**

```bash
pivpn -d
```

PiVPN'in kendi kontrolleri (IP yönlendirme, güvenlik duvarı kuralları, servis durumu); bulduğu sorunları düzeltmeyi önerir.
