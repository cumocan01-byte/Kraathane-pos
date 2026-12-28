# KRAATHANE POS - Android Studio projesi

Bu paket, KRAATHANE POS web arayüzünü Android WebView içinde açan bir Android Studio projesidir.

## APK oluşturma
1. Bilgisayarda Android Studio kurun.
2. Android Studio > Open ile bu klasörü açın.
3. Gradle senkronizasyonunun tamamlanmasını bekleyin.
4. Gerekirse Android SDK 35'i SDK Manager üzerinden yükleyin.
5. Build > Build Bundle(s) / APK(s) > Build APK(s) seçin.
6. APK, `app/build/outputs/apk/debug/app-debug.apk` yolunda oluşur.

Notlar:
- Bu çalışma ortamında Android SDK/Gradle bulunmadığı için imzalı/kurulabilir APK derlenemedi.
- Uygulama kayıtlarını Android WebView yerel depolamasında tutar. Cihaz temizliği veya uygulama kaldırma verileri silebilir; uygulamadaki JSON yedekleme özelliğini kullanın.
- Gerçek ticari kullanım öncesinde farklı Android cihazlarda test, otomatik yedekleme ve kullanıcı yetkilendirmesi eklenmelidir.
