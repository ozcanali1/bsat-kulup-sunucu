# Bilişim Kulübü Sunucusu

**Ad Soyad:** Ali Özcan
**Port:** 8033

## Yapılan Adımlar

- **Adım 0:** GitHub üzerinde `bsat-kulup-sunucu` adında herkese açık depo oluşturdum, SSH anahtarımı tanımlayıp depoyu Ubuntu ortamıma klonladım ve `kanitlar/` klasörünü hazırladım.
- **Adım 1:** `free`, `df`, `nproc` ve `ip` komutlarıyla sistemin bellek, disk, işlemci çekirdeği ve ağ arayüzü bilgilerini inceleyip kaydettim.
- **Adım 2:** `kulup` grubunu oluşturup kendi kullanıcımı ekledim, `/srv/kulup` klasörünü açıp sahiplik ve `drwxrwxr-x` izinlerini ayarladım.
- **Adım 3:** Nginx web sunucusunu kurdum, ayar dosyasında portu `8033` ve kök dizini `/srv/kulup` olarak güncelledim, yapılandırmayı test edip servisi başlangıçta açılacak şekilde etkinleştirdim.
- **Adım 4:** `duyurular.txt` dosyasından HTML sayfası üreten `duyuru.sh` betiğini yazdım, çalıştırma izni verdim ve `crontab` ile her 5 dakikada bir otomatik çalışmasını doğruladım.
- **Adım 5:** `ss` ve `grep` ile 8033 portunun dinlendiğini, `curl -I` ile `200 OK` yanıtı döndüğünü ve Windows tarayıcısından sayfanın açıldığını doğruladım.
- **Adım 6:** `journalctl` ile Nginx servisinin son 5 sistem günlüğü satırını ve `tail` ile `/var/log/nginx/access.log` erişim günlüğünün son 5 satırını inceleyip kaydettim.
- **Adım 7:** `~/yedek` klasörünü oluşturup `/srv/kulup` dizinini `tar` ile tarihli `.tar.gz` arşivine yedekledim ve arşiv içeriğini açmadan listeledim.

## Yapay Zekâ Kullanımı

Komutların ne işe yaradığını anlamak, karşılaştığım hataları (örneğin Nginx ayarındaki `/svr/kulup` yazım hatası sonucu oluşan 404 hatasını) teşhis etmek ve çıktıların ödev yönergesine uygunluğunu kontrol etmek için yapay zekâdan yararlandım.
