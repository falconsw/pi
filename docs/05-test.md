# 5. Dışarıdan test

Evdeki Wi-Fi'dan test etmek yanıltıcıdır; telefon evden çıkmış gibi davranmalı.

1. Telefonda **Wi-Fi'ı kapatın**, mobil veri açık kalsın.
2. WireGuard uygulamasında `Ev` tünelini açın.
3. Pi'da bağlantıyı görün:

   ```bash
   pivpn -c
   # ya da
   sudo wg show
   ```

   `latest handshake: … seconds ago` ve artan `transfer` değerleri görüyorsanız tünel kuruldu.
4. Telefonda <https://ifconfig.me> açın: **evin IP adresi** görünmeli.
5. Wi-Fi'ı tekrar açıp aynı testi yapın (başka bir Wi-Fi, örn. iş yeri ya da kafe idealdir).

El sıkışma görünmüyorsa: [sorun giderme](06-sorun-giderme.md).

## Ne zaman açık olsun?

iOS'ta tünelin ayarlarında **İsteğe Bağlı Etkinleştirme (On-Demand)** ile tüneli mobil veride ve belirli Wi-Fi'lar dışında otomatik açtırabilirsiniz; evin Wi-Fi'ını hariç tutun.

Sıradaki: [6. Sorun giderme](06-sorun-giderme.md)
