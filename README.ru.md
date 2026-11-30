### ЯЗЫК - **RU** | [EN](README.md)

# Watch

Watch — каталог фильмов с поиском, карточками, регистрацией, избранным, историей просмотров и отзывами. Бэкенд на FastAPI хранит пользовательские данные в PostgreSQL и получает сведения о фильмах из TMDB. Интерфейс написан на JavaScript, HTML и CSS.

## Локальный запуск

1. Установите Docker с Docker Compose.
2. В корневом файле `.env` укажите свой ключ TMDB в `TMDB_API_KEY`, задайте уникальный `SECRET_KEY` для подписи JWT и установите `USE_TMDB_CACHE=false` для запросов к TMDB. Не добавляйте локальные значения в коммиты.
3. Выполните в корне репозитория:

~~~sh
docker compose up --build
~~~

| Компонент | Адрес |
| --- | --- |
| Веб-интерфейс | http://localhost:8080 |
| Документация FastAPI | http://localhost:8000/docs |
| Locust | http://localhost:8089 |

Подключение бэкенда к PostgreSQL задаётся в Docker Compose. Для работы с готовыми ответами из [backend/cache/tmdb](backend/cache/tmdb) включите `USE_TMDB_CACHE=true`. Кэш покрывает ограниченный набор запросов.

## Тестирование

Установите зависимости из [requirements.txt](requirements.txt) и выполните `python -m pytest -q` из корня репозитория. Сценарии нагрузки на API находятся в [locust/load_test.py](locust/load_test.py). Их можно запустить через интерфейс Locust.

[Лицензия MIT](LICENSE)
