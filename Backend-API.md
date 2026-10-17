# Backend API

FastAPI service, default port `8000`. Interactive docs are served at `/docs`. The admin panel reaches it through the `/api` proxy, which strips the prefix.

There is no authentication. See the security note in the repository README.

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/` | Liveness message |
| GET | `/health` | Checks Neo4j connectivity; `503` if unreachable |
| POST | `/graphs` | Save a graph (upsert by name) |
| GET | `/graphs` | List saved graphs |
| GET | `/graphs/{graph_id}` | Load one graph with nodes, edges and text |
| PUT | `/graphs/{graph_id}/text` | Store the humanized graph description |
| POST | `/graphs/{graph_id}/embeddings` | Generate and store one embedding per node |
| POST | `/graphs/{graph_id}/search` | Hybrid search with a synthesized answer |

### POST `/graphs`

Body:

```json
{
  "name": "Clothes Catalog",
  "nodes": [
    {
      "id": "product-ts01",
      "type": "graph",
      "position": {"x": 0, "y": 220},
      "data": {
        "name": "Everyday Tee",
        "type": "Product",
        "description": "Soft everyday cotton T-shirt.",
        "properties": [
          {"name": "price", "type": "float", "value": 19}
        ]
      }
    }
  ],
  "edges": [
    {
      "id": "edge-1",
      "source": "product-ts01",
      "target": "size-m",
      "relationship": "is available in",
      "key": "AVAILABLE_IN",
      "properties": [{"name": "stock", "type": "integer", "value": 8}]
    }
  ]
}
```

Returns `{message, status, id, name, nodes, edges}`. A blank name returns `422`. Re-saving keeps stored embeddings for nodes that still exist.

### POST `/graphs/{graph_id}/embeddings`

Body: `{"nodes": [{"id": "...", "text": "..."}]}`. All texts are embedded in one OpenRouter call.

Returns `{status, message, count, dimensions}`. Errors: `422` with no nodes, `502` if OpenRouter fails or the key is missing, `404` for an unknown graph.

### POST `/graphs/{graph_id}/search`

Body: `{"query": "waterproof jacket in size M", "limit": 5}`. `limit` is 1 to 50, default 5.

Steps:

1. The query is embedded.
2. A Neo4j vector search returns the closest nodes.
3. Each match's relationships, with their properties, are read live from Neo4j.
4. An LLM writes an answer grounded in those nodes and relationships.

Response:

```json
{
  "query": "...",
  "results": [
    {
      "id": "product-ja01",
      "catalogId": "5b1f...",
      "name": "Trail Shell Jacket",
      "type": "Product",
      "description": "...",
      "properties": [{"name": "price", "type": "float", "value": 89}],
      "score": 0.83,
      "embeddingText": "...",
      "relationships": [
        {"relationship": "is available in", "direction": "outgoing", "otherId": "size-m", "otherName": "M", "properties": [{"name": "stock", "type": "integer", "value": 2}]}
      ]
    }
  ],
  "answer": "..."
}
```

`answer` is `null` when there are no results or answer synthesis fails; results are still returned in that case. Errors: `422` for a blank query, `502` if the query can't be embedded, `404` for an unknown graph.

## Schemas

### NodeProperty

| Field | Type | Notes |
|---|---|---|
| `name` | string | Up to 200 characters |
| `type` | `string` \| `integer` \| `float` | Default `string` |
| `value` | string \| number | Converted to match `type` |

Conversion rules:

- `string`: any value is stringified; longer than 2000 characters is rejected.
- `integer`: accepts whole numbers and numeric strings. `12.5` and `abc` are rejected.
- `float`: accepts numbers and numeric strings. `abc`, `nan` and `inf` are rejected.

Numbers are stored as numbers in Neo4j, and also as native `prop_<name>` node properties for Cypher comparisons; see [[Numeric Properties]]. Graphs saved before typed properties existed have no `type` and load as `string`.

### Catalog id

Every node carries a `catalogId`: the id of the saved graph (catalog) it belongs to. The server sets it on save, and any value a client sends is ignored. It is returned on loaded nodes and on search results.

- Search only returns nodes whose `catalogId` matches the `graph_id` in the path, so one catalog can be searched on its own.
- Node ids only need to be unique within a catalog. Two catalogs may both contain `brand-kindred` without sharing or overwriting each other's node.
- Nodes saved before `catalogId` existed are stamped with their graph's id on backend startup and on the next save.
- Search reads the shared vector index, over-fetching `max(limit * 10, 50)` candidates and then filtering to the catalog. With many large catalogs, a catalog's best matches can be crowded out of that window; raise the over-fetch or add a per-catalog index if that happens.

### RelationshipFact

Each entry in a search result's `relationships`: `relationship`, `direction`, `otherId`, `otherName` and `properties` (the edge's properties, for example `stock`). The answer context includes them, for example "Trail Shell is available in M (stock=2)."

### GraphEdge

| Field | Type | Notes |
|---|---|---|
| `id`, `source`, `target` | string | |
| `relationship` | string | Display label |
| `key` | string, optional | Stable relationship name such as `AVAILABLE_IN` |
| `properties` | list of NodeProperty | Typed values on the edge, such as `stock`. Up to 50. |
| `bend` | `{x, y}`, optional | Admin panel edge offset |
| `sourceHandle`, `targetHandle` | string, optional | Admin panel handle ids |

### Limits

| Field | Limit |
|---|---|
| Short text (names, ids, types) | 200 characters |
| Medium text (descriptions, queries, property values) | 2,000 characters |
| Long text (graph text) | 20,000 characters |
| Properties per node | 200 |
| Nodes per request | 5,000 |
| Edges per request | 20,000 |
