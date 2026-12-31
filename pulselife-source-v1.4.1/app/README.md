# Pulse Life 1.4.0

Русскоязычное приложение для личного трекинга тренировок, сна, питания, воды, целей и привычек. Данные сохраняются локально; при желании пользователь может войти в свой Supabase-аккаунт и вручную синхронизировать данные.

## Запуск
1. Установить Node.js LTS.
2. `npm install`
3. `npm run dev`
4. Для production: `npm run build`

## Android
После установки Android Studio / Android SDK и JDK 21:
- `npx cap add android` (один раз)
- `npm run build`
- `npx cap sync android`
- `npx cap open android`

APK можно собрать в Android Studio: Build → Build Bundle(s) / APK(s) → Build APK(s).

## Supabase
Переменные находятся в `.env`. Используется только publishable/anon key, никогда не помещайте service_role key в клиентское приложение. SQL для таблицы и RLS находится в `supabase-schema.sql`. В Supabase Authentication настройте Email provider и redirect URLs под ваш домен/приложение.

Синхронизация сейчас ручная. Восстановление из облака заменяет локальные данные после подтверждения. Перед сбросом данных экспортируйте резервную копию.


## Автоматическая сборка APK

См. [BUILD_ANDROID.md](BUILD_ANDROID.md): в проект добавлен GitHub Actions workflow для сборки Android APK и публикации его как artifact.
