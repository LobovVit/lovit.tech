# Архитектура lovit.tech

[Статический интерфейс](../frontend/) обслуживает Nginx. [Go API](../backend/cmd/main.go)
обслуживает `/ping` и маршруты OIDC. Вход начинается на `/auth/authorize`;
старые `/auth/login` и `/auth/signup` завершаются ответом 503.

## Вход и данные

Вход через ZITADEL использует отдельный confidential client, Authorization Code
с PKCE и проверки issuer, audience, nonce и state. `GET /auth/me` сообщает
только состояние входа. Права на платные функции определяются соответствующим продуктом.

[Реестр сессий](../backend/internal/identity/sessions.go) живёт в памяти одного
экземпляра. Host-only cookie имеет флаги Secure, HttpOnly и SameSite=Lax.
Сессия ограничена 12 часами. После перезапуска нужен повторный вход.

Общий выход проверяет Origin, завершает локальную сессию и направляет к OIDC
end-session. `/auth/backchannel-logout` принимает подписанное уведомление об
отзыве. Область отзыва зависит от сессии провайдера. Постоянной пользовательской
базы у этого сайта нет.

## Исторический стек

Исходники Tarantool сохранены в [tarantool/](../tarantool/). Он относится к
[экспериментальному Compose](../docker-compose.legacy.yml). В рабочей схеме
статический сайт и Go API используют [основной Compose](../docker-compose.yml).
