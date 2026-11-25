# Siber Güvenlik Eğitimi (Android)

Kurum personeline siber güvenlik eğitimi vermek için hazırlanmış bir Android uygulaması prototipi. Kullanıcı giriş
yaptıktan sonra eğitim içeriklerine (video ve doküman) ulaşır, çoktan seçmeli testleri çözer; yönetici ekranlarından
kullanıcı ve rol eklenip güncellenebilir.

> **Not:** Bu depo 2019 yılında eğitim/örnek amaçlı yazıldı ve artık güncellenmiyor. Bağımlılıkları ve Android Gradle
> eklentisi çok eskidir, bilinen güvenlik açıkları içerebilir; üretimde kullanmayın.

## İçerik

Uygulama veritabanı kullanmaz; kullanıcılar, roller ve test soruları `data/StaticList.java` içinde bellekte
tutulur, yapılan değişiklikler uygulama kapanınca kaybolur.

| Paket (`app/src/main/java/tr/edu/ufuk/siberguvenlikegitimi/`) | Ne yapar |
|---|---|
| `MainActivity` | Giriş ekranı; kullanıcı adı ve şifreyi `StaticList` içindeki kayıtlarla karşılaştırır |
| `GirisMainActivity` | Giriş sonrası ana menü: Yönetici, Eğitimler, Testler |
| `education/` | Eğitim listesi, `res/raw/egitimvideo.mp4` dosyasını oynatan video ekranı ve doküman ekranı (örnek metin) |
| `test/` | Test listesi, çoktan seçmeli soru ekranı ve sonuç ekranı |
| `manager/` | Kullanıcı ve rol ekleme, listeleme, güncelleme ve silme ekranları |
| `entity/`, `genericList/`, `util/` | Veri sınıfları ve liste görünümleri için özel adaptörler |

## Teknolojiler

- Java, Android SDK 25 (en düşük API 17), Build Tools 25.0.3
- Android Gradle eklentisi 2.3.3, Gradle 3.3 (wrapper ile)
- Android Support Library (`appcompat-v7` 25.3.1, `constraint-layout` 1.0.2), JUnit 4.12, Espresso 2.2.2

## Çalıştırma

1. Depoyu Android Studio'da açın.
2. Proje çok eski Gradle sürümüyle ve artık kapalı olan `jcenter()` deposuyla yazıldığı için, güncel Android
   Studio'da derlemeden önce Gradle ve eklenti sürümlerini yükseltmek, `jcenter()` yerine `google()` ve
   `mavenCentral()` kullanmak gerekir.
3. Uygulamayı emülatörde ya da cihazda çalıştırın. Giriş için kullanılacak örnek kullanıcılar
   `data/StaticList.java` içinde tanımlıdır.
