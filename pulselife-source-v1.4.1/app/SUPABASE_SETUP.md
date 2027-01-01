# Supabase setup

1. Откройте проект Pulse Life в Supabase.
2. В SQL Editor выполните `supabase-schema.sql`, если таблица `public.user_data` и три RLS-политики ещё не созданы.
3. Проверьте Authentication → Providers → Email.
4. В настройках URL укажите корректный Site URL и Redirect URLs для вашего production-домена.
5. Для сборки задайте `VITE_SUPABASE_URL` и `VITE_SUPABASE_ANON_KEY` как build environment/secrets. Не добавляйте `service_role` в приложение.
6. В приложении зарегистрируйте отдельный аккаунт. При включённом подтверждении email сначала подтвердите адрес, затем войдите.

Каждый пользователь читает и изменяет только строку, у которой `user_id = auth.uid()`. Не отключайте RLS.
