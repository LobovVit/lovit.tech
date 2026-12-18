# lovit.tech — Digital-studio LV

Сайт студии со статическим интерфейсом и Go API для входа через LOVIT Identity.

## Локальный запуск

Для просмотра фронтенда нужен Python 3. Из корня репозитория выполните:

```sh
python3 -m http.server 8080 --bind 127.0.0.1 --directory frontend
```

Откройте [локальный сайт](http://127.0.0.1:8080/). Сценарий входа требует Go API
и настроенный OIDC-клиент. Подключение описано в [развёртывании](docs/deployment.md).

## Проверки

```sh
env -u GOROOT go -C backend test ./...
env -u GOROOT go -C backend vet ./...
node --check frontend/script.js
python3 scripts/check-doc-links.py
```

## Документация

[Оглавление документации](docs/README.md).
