# 99 Bottles

Современная версия тестового проекта 2010 года: Laravel 13, PHP 8.3 и SQLite. Внешний вид, тексты и основные взаимодействия сохранены намеренно.

## Локальный запуск

Нужен только Docker Desktop.

```bash
docker compose up --build
```

После первого запуска сайт доступен на `http://localhost:8000`. Миграции и исходные данные создаются автоматически в именованном Docker volume.

Для доступа к добавлению, редактированию и удалению создайте хеш пароля:

```bash
docker compose run --rm app php -r "echo password_hash('change-me', PASSWORD_DEFAULT), PHP_EOL;"
```

Скопируйте результат в `OWNER_PASSWORD_HASH` файла `.env`, перезапустите контейнеры и откройте `/login`. Адрес входа намеренно отсутствует в меню.

## Проверка

```bash
docker compose exec app composer test
```

Полностью пересоздать локальные данные:

```bash
docker compose down -v
docker compose up --build
```

`site-deploy.md` остаётся локальным файлом и исключён из Git. Публикация и работа с сервером не входят в локальный цикл разработки.
