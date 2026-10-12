# Configuration

Settings come from environment variables. With Docker Compose, put them in a `.env` file next to `docker-compose.yml`; Compose passes them to the services.

## Variables

| Variable | Default | Purpose |
|---|---|---|
| `NEO4J_PASSWORD` | placeholder | Neo4j password. Set a real one. |
| `OPENROUTER_API_KEY` | empty | Needed for embeddings, search and answers |
| `OPENROUTER_EMBEDDING_MODEL` | `liquid/lfm-2.5-embedding-350m:free` | Embedding model |
| `OPENROUTER_CHAT_MODEL` | `liquid/lfm-2.5-2.6b:free` | Model that writes answers |
| `EMBEDDING_DIMENSIONS` | `1024` | Output size of the embedding model |
| `SEED_CATALOG` | `data/clothes/catalog.yaml` at the repo root | Catalog definition used for seeding |
| `BACKEND_PORT` | `8000` | Host port of the API |
| `FRONTEND_PORT` | `3000` | Host port of the admin panel |
| `NEO4J_HTTP_PORT` | `7474` | Host port of the Neo4j Browser |
| `NEO4J_BOLT_PORT` | `7687` | Host port of Bolt |

The backend itself also reads `NEO4J_URI`, `NEO4J_USER` and `NEO4J_PASSWORD`; Compose sets these.

## Changing models

Set `OPENROUTER_EMBEDDING_MODEL` and `OPENROUTER_CHAT_MODEL` and restart the backend.

If the new embedding model has a different output size:

1. Set `EMBEDDING_DIMENSIONS` to that size.
2. On a database that already has the vector index, drop the index in Neo4j. It cannot be resized.
3. Restart the backend so it recreates the index.
4. Run "Generate embeddings" again for each graph. Old vectors are not comparable with the new model.

## Seed catalog in Docker

Compose mounts the repository root read-only at `/seed` in the backend container and sets `SEED_CATALOG=/seed/data/clothes/catalog.yaml`. The catalog's `source.file` is resolved relative to the catalog file, so the CSV is read from `/seed/products.csv`.

The mount also exposes `.env` inside the container. The backend already receives those values as environment variables.
