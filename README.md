# SIRKULA
Aplikasi web (HTML/JS) yang dibungkus Capacitor menjadi APK Android.

## Cara dapat APK (tanpa install Android Studio)
1. Buat repo baru di GitHub, upload seluruh isi folder ini (termasuk folder `.github`).
2. Buka tab **Actions** > workflow **Build APK** > tunggu hijau (±5 menit).
3. Unduh artifact **sirkula-apk** > ekstrak > `app-debug.apk` > pasang di HP.

## Cara lokal (butuh Node 22, JDK 21, Android SDK)
npm install && npx cap add android && npx cap sync android
cd android && ./gradlew assembleDebug
APK: android/app/build/outputs/apk/debug/app-debug.apk
