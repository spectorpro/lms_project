## Запуск через Docker Compose

1. Скопируйте `.env.template` в `.env` и заполните значения:
   cp .env.example .env
2. Соберите и запустите все сервисы одной командой:
   docker-compose up -d --build
3. Приложение доступно на http://localhost
4. Создайте суперпользователя:
   docker compose exec app python manage.py createsuperuser
5. Остановка: docker-compose down
6. Полная очистка (с удалением данных): docker-compose down -v
