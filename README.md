# Çıkışa Kaç - Android projesi

Oyun (`www/index.html`) Capacitor ile Android uygulamasına sarıldı. Telefon yere paralel tutulunca nokta durur, eğdikçe o yöne gider. Ekran yatay kilitli ve oyun sırasında kapanmaz.

## Telefonda denemek

1. Android Studio'yu kur: https://developer.android.com/studio
2. Android Studio'da "Open" de ve bu klasörün içindeki `android` klasörünü seç. İlk açılışta Gradle bir şeyler indirir, bitmesini bekle.
3. Telefonda Ayarlar > Telefon hakkında > "Yapı numarası"na 7 kez dokun, sonra Geliştirici seçenekleri'nden "USB hata ayıklama"yı aç.
4. Telefonu USB ile bağla, Android Studio'da yeşil ▶ (Run) düğmesine bas.

## Play Store'a yüklemek

1. Paket adını değiştir. Şu an `com.cikisakac.game` yazıyor. Play Store'da her uygulamanın paket adı benzersiz olmalı, kendi adınla değiştirmek en güvenlisi (ör. `com.seninadin.cikisakac`). Bunu kendin yapmak zor olabilir, istersen bana söyle yeniden hazırlayayım.
2. Android Studio'da Build > Generate Signed App Bundle / APK > Android App Bundle seç. "Create new" ile yeni bir anahtar (keystore) oluştur. Bu dosyayı ve şifresini kaybetme, her güncellemede lazım.
3. Çıkan `.aab` dosyasını Google Play Console'a yükle: https://play.google.com/console (tek seferlik kayıt ücreti var).
4. Mağaza sayfası için lazım olanlar: 512x512 uygulama ikonu, 1024x500 öne çıkan görsel, birkaç ekran görüntüsü, kısa ve uzun açıklama, gizlilik politikası bağlantısı (veri toplamasan da isteniyor), içerik derecelendirmesi anketi.
5. Yeni kişisel hesaplarda yayından önce kapalı test (belirli sayıda test kullanıcısıyla belirli gün) şartı olabilir. Güncel kuralı Play Console'da kontrol et.

## Oyunu değiştirmek

`www/index.html` dosyasını düzenle, sonra bu klasörde:

```
npm install
npx cap sync android
```

İkonu değiştirmek için Android Studio'da: sağ tık `app` > New > Image Asset.

## Bilgisayara Android Studio kurmadan APK almak (GitHub ile)

1. github.com'da ücretsiz hesap aç ve yeni bir depo (repository) oluştur.
2. Bu klasörün içindeki her şeyi (`.github` klasörü dahil) depoya yükle ("Add file" > "Upload files").
3. Depoda Actions sekmesine gir, "APK derle" iş akışını seç ve "Run workflow" de. Birkaç dakika sürer.
4. İş bitince çalışma sayfasının altındaki "Artifacts" bölümünden `cikisa-kac-apk` dosyasını indir. İçinden `app-debug.apk` çıkar.
5. APK'yı telefona at, açıp kur. Telefon "bilinmeyen kaynak" izni isteyebilir, izin ver.

Bu APK kendi telefonunda denemek ve arkadaşlarına göndermek içindir. Play Store için imzalı `.aab` dosyası gerekir, yukarıdaki "Play Store'a yüklemek" bölümüne bak.
