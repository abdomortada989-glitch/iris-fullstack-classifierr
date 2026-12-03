# Iris Full-Stack Classifier

- **Description:** Extend the FastAPI Iris classifier with a web UI and PostgreSQL inference logging, all runnable with Docker Compose.
- **Inputs:** Sepal length, sepal width, petal length, and petal width in centimetres.
- **Classes:** Setosa, versicolor, and virginica.

## Assignment

- Create a `ui/` directory with a Streamlit app for entering the four measurements.
- Send the measurements from the UI to the API's `POST /predict` endpoint and display the predicted species.
- Add a `ui/Dockerfile` to build and run the Streamlit app.
- Add a root-level `compose.yaml` with services for the API, UI, and PostgreSQL.
- Use the lightweight official PostgreSQL image `postgres:16-alpine` and configure a persistent data volume.
- Create `api/.env` with a `DATABASE_URL` for the Compose PostgreSQL service, for example:
  `DATABASE_URL=postgresql://postgres:postgres@db:5432/iris`
- Keep the database name, user, and password consistent between `api/.env` and the Compose PostgreSQL settings.
- Configure the UI to call the API at `http://api:8000` from inside Compose; use the Compose service name, not `localhost`.
- Start the full stack from the project root with `docker compose up --build`.
- Verify the UI prediction, API docs at `http://localhost:8000/docs`, and inference records in PostgreSQL.

## Run the full stack

From the project root:

```bash
docker compose up --build
```

| Service | URL |
|---|---|
| Streamlit UI | <http://localhost:8501> |
| API docs | <http://localhost:8000/docs> |
| PostgreSQL | `db:5432` inside Compose (data persisted in the `pgdata` volume) |

The UI calls the API at `http://api:8000` (the Compose service name). The API
reads `DATABASE_URL` from `api/.env`, which matches the PostgreSQL settings in
`compose.yaml` (`postgres` / `postgres` / `iris`).

## Verify inference logging

After making a prediction in the UI, query the database:

```bash
docker compose exec db psql -U postgres -d iris -c "SELECT * FROM inferences ORDER BY id DESC;"
```

Stop the stack with `docker compose down` (add `-v` to also delete the data volume).
