# 7. Güvenlik ve bakım

## Dışarıya açık olan tek şey

Modemde yalnız **UDP 51820** açık olmalı. SSH'yi (22) ya da Pi'daki başka bir servisi dışarıya yönlendirmeyin; dışarıdayken önce tüneli açıp sonra `ssh` ile evdeki adrese bağlanırsınız.

WireGuard, doğru anahtarı olmayan birinden gelen pakete **hiç cevap vermez**; dışarıdan bakan biri portun açık olduğunu bile anlayamaz.

## Anahtarlar

- Her cihaz için ayrı profil açın; bir profili birden çok cihazda kullanmayın.
- Karekodu ve `.conf` dosyalarını paylaşmayın, ekran görüntüsünü almayın, buluta yedeklemeyin.
- Telefon kaybolursa ya da bir anahtar sızdıysa profili hemen silin:

  **Pi'da:**

  ```bash
  pivpn -r iphone
  ```

  Sonra yeni bir profil açıp karekodla yeniden ekleyin.
- Profil dosyalarına ihtiyacınız kalmadıysa Pi'daki `~/configs/*.conf` kopyalarını silebilirsiniz (sunucu tarafı `/etc/wireguard` altında kalır).

## Güncellemeler

- PiVPN kurulumunda **otomatik güvenlik güncellemelerini** açtıysanız (`unattended-upgrades`) sistem güvenlik yamalarını kendi alır. Kontrol: `systemctl is-enabled unattended-upgrades`.
- Ara sıra tam güncelleme: `sudo apt update && sudo apt full-upgrade -y`
- PiVPN betiklerini güncellemek: `pivpn -up`
- Yedek: `pivpn -bk` (profiller ve ayarlar; yedeği güvenli bir yerde saklayın, gizli anahtarlar içerir).

## Pi'ın şifresi

Kurulumda belirlediğiniz şifreyi bir parola yöneticisine kaydedin. Unutursanız [sorun giderme](06-sorun-giderme.md#şifreyi-unuttum) bölümündeki yöntemle sıfırlanır, ama karta fiziksel erişim gerekir.
