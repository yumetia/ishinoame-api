# ishinoame-api

Flask API for the Ishi no Ame game: player registration, login (JWT), score submission and leaderboard. Data lives in PostgreSQL (Neon).

Game repository: https://github.com/yumetia/IshiNoAme

## Endpoints

| Method | Route | Auth | Purpose |
| --- | --- | --- | --- |
| POST | `/register` | no | Create a player |
| POST | `/login` | no | Return a JWT |
| POST | `/submit-score` | Bearer token | Save the best score |
| GET | `/top` | no | Leaderboard |
| GET | `/check-username/<username>` | no | Username availability |

## Environment variables

| Name | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string |
| `SECRET_KEY` | JWT signing key |
| `DB_SSLMODE` | Optional, defaults to `require` |
| `TEST_DATABASE_URL` | Separate database used by the tests |

## Run locally

```bash
pip install -r requirements.txt
python api.py
```

## Tests and lint

```bash
pytest
ruff check .
```

## Docker

```bash
docker build --target dev -t ishinoame-api-dev .   # runs pytest
docker build --target prod -t ishinoame-api .      # gunicorn image
```

## CI/CD

GitHub Actions (`.github/workflows/pipeline.yml`) on push and pull request to `main` and `dev`: lint (ruff), tests (pytest with a Postgres service), then on push a production image is published to GHCR and an email reports the result. Required repository secrets for the email: `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_TO`.
