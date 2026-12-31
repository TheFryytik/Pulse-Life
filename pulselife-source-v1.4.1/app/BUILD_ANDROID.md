# Сборка Pulse Life для Android

В проект добавлен GitHub Actions workflow `.github/workflows/android-apk.yml`. Он автоматически устанавливает Node.js, Java 21 и Android SDK, собирает веб-часть, создаёт проект Capacitor и формирует APK.

## Получение APK через GitHub Actions

1. Создайте пустой репозиторий GitHub и загрузите в него содержимое этой папки проекта.
2. Откройте вкладку **Actions** репозитория и разрешите запуск workflows, если GitHub попросит.
3. Запустите **Build Pulse Life APK** через **Run workflow** (или дождитесь сборки после push в `main`).
4. После статуса **Success** откройте завершённый запуск и скачайте artifact **Pulse-Life-debug-APK**. Внутри будет `app-debug.apk`.

## Облачная синхронизация Supabase (необязательно для сборки)

Чтобы облачная синхронизация работала в APK, добавьте в Settings → Secrets and variables → Actions → New repository secret:

- `VITE_SUPABASE_URL` — URL проекта Supabase.
- `VITE_SUPABASE_ANON_KEY` — publishable/anon key проекта.

Без этих секретов APK всё равно соберётся и будет работать локально, но облачная синхронизация будет отключена. Никогда не добавляйте `service_role` key в приложение.

## Локальная сборка

Требуются Node.js 22, JDK 21, Android SDK Platform 35 и Build Tools 35.0.0:

```bash
npm install
npm run build
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

APK появится в `android/app/build/outputs/apk/debug/app-debug.apk`.
