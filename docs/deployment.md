# Развёртывание lovit.tech

## Рабочая схема

Внешний Nginx завершает TLS для `lovit.tech` и `www.lovit.tech`, перенаправляет
www на основной домен и передаёт запросы по VPN к Traefik в сети `homelab`.
Traefik направляет их в `web`, который обращается к `backend:8080` через
приватную сеть. Контейнеры из [основного Compose](../docker-compose.yml) не
публикуют порты.

Пути к рабочей директории, конфигурации Nginx и Certbot webroot зависят
от установки. В защищённом `.env` нужны
`OIDC_ISSUER`, `OIDC_CLIENT_ID` и `OIDC_CLIENT_SECRET`. Для клиента сайта
используйте callback `https://lovit.tech/auth/callback` и back-channel
`https://lovit.tech/auth/backchannel-logout`.

## Выпуск и откат

Доставьте `frontend/`, `backend/`, `deploy/` и основной Compose из одной
ревизии. Сохраните предыдущую ревизию и выполните команды в рабочей директории.

```sh
docker compose config --quiet
docker compose up -d --build --wait
docker compose ps
curl -f https://lovit.tech/ping
```

Если меняется вход, проверьте callback, `/auth/me` и общий выход. Для отката
повторите запуск из предыдущего checkout. Перезапуск сбрасывает локальные сессии.
[Compose только для backend](../docker-compose.backend.yml) и старые ручные
workflow относятся к прежнему способу выкладки.
