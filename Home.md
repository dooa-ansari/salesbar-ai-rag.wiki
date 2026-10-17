# Salesbar AI RAG

Salesbar replaces the regular search bar. It shows matching results, falls back to similar or popular items, and acts like a salesperson when nothing fits.

## Pages

- [[Catalog Definition]]: the `catalog.yaml` format
- [[Seed Data]]: `products.csv`, how the seed graph is built, and how to load it
- [[Backend API]]: endpoints and request/response schemas
- [[Numeric Properties]]: typed numbers, price queries and the text-price migration
- [[Configuration]]: environment variables, models and the vector index

## Repository layout

| Path | Contents |
|---|---|
| `ai-core-backend/` | FastAPI service, Neo4j and OpenRouter clients, seed loader |
| `admin-panel/` | React graph editor and search panel |
| `data/clothes/catalog.yaml` | Catalog definition for the clothes demo |
| `products.csv`, `products.md` | Demo product data and its data dictionary |
| `docker-compose.yml` | Neo4j, backend and admin panel |
