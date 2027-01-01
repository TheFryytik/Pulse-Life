# Сборка Pulse Life 1.5.0 для Android

В корне репозитория workflow `.github/workflows/android-apk.yml` запускает npm и Capacitor из `pulselife-source-v1.5.0/app`. Для этой версии сохраните такую рабочую директорию в командах установки и сборки.

## Получение APK
1. Скопируйте содержимое папки `app` в `pulselife-source-v1.5.0/app`.
2. В workflow укажите `working-directory: pulselife-source-v1.5.0/app` для шагов npm и Capacitor.
3. Запустите **Build Android APK** через GitHub Actions.
4. Скачайте artifact `Pulse-Life-debug-APK` из успешного запуска.

Node.js 22, JDK 21, Android SDK Platform 35, Build Tools 35.0.0. Команды: `npm install`, `npm run build`, `npx cap add android`, `npx cap sync android`, затем `cd android && ./gradlew assembleDebug`.

Для облачной синхронизации добавьте GitHub Actions secrets `VITE_SUPABASE_URL` и `VITE_SUPABASE_ANON_KEY`. Никогда не помещайте `service_role` key в клиентское приложение.
