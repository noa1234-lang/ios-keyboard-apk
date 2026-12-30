# iOS Klavye

Android'de WebView içinde çalışan, özel tasarımlı Türkçe ekran klavyesi.

## APK indir

[⬇️ APK'yı indir](https://github.com/noa1234-lang/ios-keyboard-apk/releases/latest/download/app-debug.apk)

İlk sürüm oluşturulurken veya yeni bir commit derlenirken APK, [Actions](https://github.com/noa1234-lang/ios-keyboard-apk/actions) sayfasındaki iş akışı çıktılarında da bulunur. Sürümlü APK indirme bağlantısı ilk GitHub Release yayımlandıktan sonra çalışır.

## Özellikler

- Harf, büyük harf, rakam ve sembol düzenleri
- Boşluk, silme ve emoji tuşları
- Arama tuşu; yazılan metni uygulama içinde gösterir
- Android 6.0 ve üzeri

## Yerel derleme

Android SDK ve Gradle 8.9 kurulu bir ortamda:

```sh
gradle assembleDebug
```

APK: `app/build/outputs/apk/debug/app-debug.apk`
