# desktopapplication-api-database

# Veri Yönetimi ve API Entegrasyon Sistemi
#BU ÇALIŞMA YUNUS EMRE BAYBURTLU, DEFNE KOÇ VE HAVVA SUDE ERKAN'A AİTTİR.

Proje; verilerin güvenli bir şekilde saklanması, işlenmesi ve son kullanıcıya sunulması süreçlerini uçtan uca simüle etmek amacıyla geliştirilmiş katmanlı bir mimari uygulamasıdır.

---

##  Özellikler

* **Modüler Mimari:** Veritabanı (Veri), Flask (Mantık) ve Masaüstü/Terminal (Sunum) katmanları birbirinden tamamen bağımsız ve izole çalışır.
* **Veri Güvenliği:** Veritabanı işlemlerinde SQL Injection saldırılarına karşı tamamen parametreli sorgular (parameterized queries) kullanılmıştır.
* **Gerçek Zamanlı İletişim:** İstemci (Masaüstü) ve sunucu (API) arasında JSON formatında standart RESTful HTTP haberleşmesi sağlanır.
* **Çoklu İş Parçacığı (Multi-threading):** Sunucu katmanı ana program akışını kilitlemeden arka planda bağımsız bir iş parçacığı (daemon thread) olarak çalışır.
* **Teknoloji Yığını:** Python 3.x dili temelinde; veritabanı için PostgreSQL (psycopg2), API için Flask ve iletişim için Requests kütüphaneleri kullanılmıştır.

---

##  Proje Yapısı

* **database_manager.py:** Veri Katmanı; PostgreSQL bağlantısını yönetir, SQL sorgularını (CRUD) çalıştırır ve verileri Dictionary formatında döndürür.
* **api_service.py:** Mantık Katmanı; Flask tabanlı HTTP sunucusudur, gelen istekleri (GET, POST, DELETE) karşılar ve veritabanı katmanıyla konuşur.
* **desktop_app.py:** Sunum Katmanı; kullanıcının verileri listelediği, eklediği ve sildiği arayüzdür, işlemlerini doğrudan API üzerinden gerçekleştirir.
* **main.py:** Sistem Kontrolcüsü; arka planda API servisini otomatik olarak başlatır ve tüm sistemin senkronize entegrasyonunu sağlar.

---

##  Kurulum ve Çalıştırma

* **Veritabanı Hazırlığı:** PostgreSQL üzerinde `robotik_db` adında bir veritabanı ve içerisinde `id`, `isim`, `deger` sütunlarına sahip `veriler` tablosunu oluşturun. (Not: `database_manager.py` içerisindeki bağlantı şifresi ve kullanıcı bilgilerini kendi yerel veritabanınıza göre düzenlemeyi unutmayın.)
* **Gerekli Kütüphaneleri Yükleyin:** Bilgisayarınızda terminal (komut satırı) açarak projenin çalışması için gerekli kütüphaneleri `pip install flask psycopg2 requests` komutuyla yükleyin.
* **Sunucuyu ve Sistemi Başlatın:** Projenin ana dizininde bir terminal açıp `python main.py` komutunu çalıştırarak API servisini `127.0.0.1:5000` adresinde aktif hale getirin.
* **Uygulama Arayüzünü Açın:** Sunucu arka planda çalışmaya devam ederken yeni bir terminal penceresi açın ve `python desktop_app.py` komutuyla kullanıcı arayüzünü başlatın.

