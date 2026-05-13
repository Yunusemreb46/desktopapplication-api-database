# desktopapplication-api-database

#BU ÇALIŞMA YUNUS EMRE BAYBURTLU,DEFNE KOÇ VE HAVVA SUDE ERKAN'A AİTTİR.

Bu proje; masaüstü arayüzü üzerinden kullanıcıdan alınan verileri bir REST API servisi aracılığıyla PostgreSQL veritabanına ileten; veri ekleme, silme ve listeleme (CRUD) işlemlerini çok katmanlı bir mimaride gerçekleştiren bir yönetim sistemidir.

Proje, sorumlulukların ayrılması (Separation of Concerns) ilkesine dayanarak 4 ana katmandan oluşmaktadır:

Veritabanı Katmanı: PostgreSQL ile kalıcı depolama.
API Sunucu Katmanı: Flask ile veri trafiği yönetimi.
İstemci (Client) Katmanı: Terminal tabanlı kullanıcı arayüzü.
Orkestrasyon Katmanı: Tüm sistemin senkronize başlatılması.

Nesne Yönelimli Programlama (OOP) Yapısı
Proje, Programlama 2 standartlarına uygun olarak ileri düzey OOP prensiplerini barındırır:

Kapsülleme (Encapsulation): DatabaseManager sınıfı içinde veritabanı kimlik bilgileri __config gibi özel (private) değişkenlerde saklanarak korunmuştur.


Kalıtım (Inheritance): DesktopInterface sınıfı, BaseClient sınıfından miras alarak ortak metodları kullanır ve kod tekrarını önler.


Bileşim (Composition): ApiService sınıfı, kendi içinde bir DatabaseManager nesnesi barındırarak modüller arası işlevsel bağ kurar.


Hata Yönetimi (Error Handling): try-except blokları ile kullanıcı hataları ve bağlantı kopmaları yönetilir.

1. database_manager.py
Veritabanı ile doğrudan muhatap olan katmandır. SQL sorgularını (SELECT, INSERT, DELETE) çalıştırır ve veritabanı bağlantı havuzunu yönetir.

2. api_service.py
İstemciden gelen HTTP isteklerini (GET, POST, DELETE) karşılayan bir REST API servisidir. Veritabanından gelen ham veriyi JSON formatına dönüştürerek istemciye iletir.

3. desktop_app.py
Kullanıcının veri eklediği, sildiği ve listelediği arayüzdür. Kullanıcı dostu bir terminal menüsü sunar ve hatalı girişleri denetler.

4. main.py
Sistemi hayata geçiren ana dosyadır. Çoklu iş parçacığı (Multi-threading) kullanarak API sunucusunu başlatır ve sistemi kullanıma hazır hale getirir.



Adım Adım Proje Kurulum ve Çalıştırma Rehberi

1.) Veritabanı Ortamının Hazırlanması (PostgreSQL)
Proje verileri kalıcı olarak saklamak için PostgreSQL kullanır.

Kurulum: PostgreSQL'i bilgisayarınıza kurun ve pgAdmin uygulamasını açın.

Veritabanı Oluşturma: robotik_db adında yeni bir veritabanı oluşturun.

Tablo Yapılandırması: SQL sorgu ekranına (Query Tool) aşağıdaki komutu yazarak tabloyu oluşturun:


CREATE TABLE veriler (
    id SERIAL PRIMARY KEY,
    isim VARCHAR(100) NOT NULL,
    deger INTEGER NOT NULL
);

Şifre Kontrolü: database_manager.py dosyasındaki password kısmının, kendi PostgreSQL şifrenizle aynı olduğundan emin olun.

2.) Yazılım Gereksinimlerinin Yüklenmesi
Bilgisayarınızda Python yüklü olmalıdır. Ardından, projenin bağımlılıklarını yüklemek için terminale şu komutu yazın:

pip install flask requests psycopg2-binary

3.) Sistemin Çalıştırılma Sırası
Sistem "İstemci-Sunucu" mimarisiyle çalıştığı için çalıştırma sırası kritiktir:

Ana Sunucuyu Başlatın: İlk terminali açın ve main.py dosyasını çalıştırın:

python main.py
Bu komut, Flask API sunucusunu arka planda başlatır. Terminali kapatmayın.

Masaüstü Uygulamasını Başlatın: İkinci bir terminal penceresi açın ve arayüzü çalıştırın:(İlk terminal visual studio olarak çalıştırılıp ikinci terminal olarakta cmd kullanılmıştır.)

4.)Dosya hangi konumda ve dosyada ise cmd ye orayı tanımlayın. 

5.)python desktop_app.py veya py desktop_app.py      bu kodu cmd ye yazın(2. terminal)

Artık ekrandaki menüyü (Listele, Ekle, Sil) kullanarak işlem yapabilirsiniz.




