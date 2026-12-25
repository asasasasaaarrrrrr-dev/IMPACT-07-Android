# IMPACT / 07 Android 0.1 POC
Android 8+, Android System WebView с WebGL. Исходная HTML-игра встроена в assets, сенсорный режим принудительно включён. 
## GitHub Actions
Распакуйте ZIP в корень репозитория (включая скрытую папку .github), сделайте commit и push. В Actions выберите Build Android APK, затем скачайте IMPACT-07-APK из Artifacts и распакуйте APK.
## Локально
Откройте папку в Android Studio с JDK 17, SDK 35 и Gradle 8.9. Build > Build APK(s). Или gradle assembleDebug.
Сборка и запуск на устройстве не проверены. Производительность зависит от WebView и GPU.
