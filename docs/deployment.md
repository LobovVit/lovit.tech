# Развёртывание lovit.tech

## Назначение

18 декабря 2026 года на `lovit.tech` работает [Portal Делодня](https://github.com/LobovVit/lovitPortal).
Отдельный проект Compose `lovit-site` на рабочем узле при сверке не запущен.
Схема ниже описывает прежнее размещение сайта студии. Разворачивать его можно
на изолированном стенде с отдельным доменом. До запуска замените старые адреса
в Compose, проверьте маршруты Nginx и зарегистрируйте адреса клиента Identity.

## Историческая схема

Внешний Nginx завершает TLS для `lovit.tech` и `www.lovit.tech`, перенаправляет
www на основной домен и передаёт запросы по VPN к Traefik в сети `homelab`.
Traefik направляет их в `web`, который обращается к `backend:8080` через
приватную сеть. Контейнеры из [основного Compose](../docker-compose.yml) не
публикуют порты.

Пути к рабочей директории, конфигурации Nginx и Certbot webroot зависят
от установки. В защищённом `.env` нужны
`OIDC_ISSUER`, `OIDC_CLIENT_ID` и `OIDC_CLIENT_SECRET`. Для клиента сайта
используйте пути `/auth/callback` и `/auth/backchannel-logout` на HTTPS-адресе стенда.

## Выпуск и откат

Доставьте `frontend/`, `backend/`, `deploy/` и основной Compose из одной
ревизии. Задайте `STUDIO_ORIGIN` как полный HTTPS-адрес стенда без завершающего слеша. Сохраните предыдущую ревизию и выполните команды в рабочей директории.

```sh
docker compose config --quiet
docker compose up -d --build --wait
docker compose ps
curl -f "${STUDIO_ORIGIN:?}/ping"
```

Если меняется вход, проверьте callback, `/auth/me` и общий выход. Для отката
повторите запуск из предыдущего checkout. Перезапуск сбрасывает локальные сессии.
[Compose только для backend](../docker-compose.backend.yml) и старые ручные
workflow относятся к прежнему способу выкладки.
