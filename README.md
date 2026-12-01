# Linux Kulüp Sunucusu

- Ad: Zeynep
- Port: 8022

## Adım 1 – Makine Bilgileri
Linux makinesinin RAM, disk, CPU ve ağ bilgilerini komutlarla aldım ve kanıt dosyasına kaydettim.

## Adım 2 – Klasör ve Yetkilendirme
Kulüp grubunu oluşturdum, kullanıcıyı gruba ekledim ve /srv/kulup klasörünün sahiplik ve izin ayarlarını yaptım.

## Adım 3 – Nginx Web Sunucusu
Nginx web sunucusunu kurdum. Port 8022 ve /srv/kulup dizinine göre yapılandırarak servisi çalıştırdım.

## Adım 4 – Duyuru Betiği ve Cron
Duyurular dosyasından HTML sayfası oluşturan bir betik hazırladım. Betiğin beş dakikada bir çalışması için cron görevini ayarladım.

## Adım 5 – Ağ Testleri
Sunucunun 8022 portunda dinlediğini kontrol ettim. curl ve tarayıcı üzerinden HTTP testleri yaptım.

## Adım 6 – Günlükler
Nginx servis ve erişim günlüklerini journalctl ve tail komutlarıyla inceleyerek kanıt dosyasına kaydettim.

## Adım 7 – Yedekleme
/srv/kulup klasörünü tarihli tar.gz arşivi olarak yedekledim ve arşiv içeriğini listeledim.

## Yapay Zeka Kullanımı
Yapay zekadan Linux komutlarının açıklanması, adımların uygulanması ve hata mesajlarının anlaşılması konusunda yardım aldım. Komutları terminalde kendim uygulayarak sonuçlarını kontrol ettim.
