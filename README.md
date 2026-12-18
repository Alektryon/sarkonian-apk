# Sarkonian Mesh-Tag Calculator (Android)

WebView app que embute `app/src/main/assets/index.html` (com fontes locais, funciona offline).

## Compilar o APK
- **GitHub Actions:** faça push para o GitHub; em *Actions → Build APK* descarregue o artefacto `MeshTag-debug-apk` (app-debug.apk).
- **Android Studio:** File → Open esta pasta → Build → Build APK(s).
- **Linha de comandos:** `./gradlew assembleDebug` (JDK 17 + Android SDK 34) → `app/build/outputs/apk/debug/app-debug.apk`.

Para editar a app, altere apenas `app/src/main/assets/index.html`.
