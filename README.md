# Bilişim Kulübü Sunucusu

- **Ad Soyad:** Sude Naz Göl
- **Port:** 8029

## Yapılan Adımlar

- **Adım 1 (Makineyi Tanıma):** VirtualBox üzerindeki Ubuntu makinemin donanım ve ağ bilgilerini `free -h`, `df -h /`, `nproc` ve `ip -br a` komutlarıyla inceledim (5,8 GB RAM, %34 dolu 30 GB disk, 4 çekirdek ve `10.0.2.15` IP adresi) ve `kanitlar/1-makine.txt` dosyasına kaydettim.
- **Adım 2 (Kulüp Klasörü):** `kulup` grubunu oluşturup kendi kullanıcımı gruba ekledim. `/srv/kulup` klasörünü açıp sahipliğini kendime, grubunu `kulup` olarak ve izinlerini `775` (`drwxrwxr-x`) şeklinde ayarladım.
- **Adım 3 (Web Sunucusu):** Nginx kurulumunu yapıp `/etc/nginx/sites-available/default` dosyasındaki portu `8029`, kök dizini ise `/srv/kulup` olarak değiştirdim. `nginx -t` ile test ettikten sonra servisi yeniden başlatıp açılışta otomatik çalışacak şekilde etkinleştirdim.
- **Adım 4 (Duyuru Betiği ve Cron):** `duyurular.txt` dosyasına kulüp duyurularını yazdım ve bunları HTML sayfasına çeviren `duyuru.sh` betiğindeki satır sayısı (`SAYI`) ile tarih (`ZAMAN`) kısımlarını tamamladım. Betiğe çalıştırma izni verip `crontab -e` ile her 5 dakikada bir otomatik çalışacak şekilde ayarladım ve yeni duyuru ekleyerek güncellendiğini doğruladım.
- **Adım 5 (Ağdan Kontrol):** `ss -tln` ve `grep` ile sunucunun `8029` portunu dinlediğini, `curl -I` ile `HTTP/1.1 200 OK` yanıtı verdiğini doğruladım ve Firefox üzerinden `http://localhost:8029` adresinde sayfanın açıldığını gördüm.
- **Adım 6 (Günlükler):** `journalctl` ile Nginx'in son 5 systemd kaydını ve `/var/log/nginx/access.log` dosyasından son 5 erişim kaydını alıp `kanitlar/6-gunluk.txt` dosyasına kaydettim; erişim satırlarında IP, tarih, istek türü ve HTTP yanıt kodlarını inceledim.
- **Adım 7 (Yedekleme):** Ev dizinimde `yedek` klasörünü açıp `/srv/kulup` klasörünü `tar -czf` ile bugünün tarihini taşıyan `kulup-2026-11-29.tar.gz` arşivine yedekledim ve `tar -tzf` ile arşivi açmadan içeriğini listeledim.

## Yapay Zekâ Kullanımı

Bu ödevde adımları sırayla takip etmek, komutların ve parametrelerin ne işe yaradığını anlamak, terminal çıktılarında hata olup olmadığını kontrol etmek ve duyuru metinleri için örnek fikir almak amacıyla Gemini'den destek aldım. Tüm komutları kendi Ubuntu ortamımda ne yaptığını anlayarak çalıştırdım ve her adımın çıktısını kendim inceledim.
