### LANGUAGE - [RU](README.ru.md) | **EN**

# Watch

Watch is a film catalog with search, movie details, user accounts, favorites, watch history, and reviews. The FastAPI backend stores user data in PostgreSQL and retrieves movie metadata from TMDB. The browser interface uses vanilla JavaScript, HTML, and CSS.

## Run locally

1. Install Docker with Docker Compose.
2. In the root `.env` file, set `TMDB_API_KEY` to your TMDB API key, set `SECRET_KEY` to a unique value for signing JWTs, and set `USE_TMDB_CACHE=false` for live movie data. Keep your local values out of commits.
3. From the repository root, run:

~~~sh
docker compose up --build
~~~

| Component | Address |
| --- | --- |
| Web interface | http://localhost:8080 |
| FastAPI documentation | http://localhost:8000/docs |
| Locust | http://localhost:8089 |

Docker Compose configures the PostgreSQL connection for the backend. To try the cached responses in [backend/cache/tmdb](backend/cache/tmdb), set `USE_TMDB_CACHE=true`. The cache covers a limited set of requests.

## Test the project

With the dependencies from [requirements.txt](requirements.txt) installed, run `python -m pytest -q` from the repository root. The API load scenarios are in [locust/load_test.py](locust/load_test.py) and can be run from the Locust UI.

[MIT license](LICENSE)
