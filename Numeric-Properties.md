# Numeric Properties and Price Queries

Properties can be typed (`string`, `integer`, `float`; see [[Backend API]]). Numeric properties are also stored as native Neo4j properties, so Cypher compares and sorts them as numbers. Prices no longer need to be kept as text.

## How numeric values are stored

On save, each node keeps its full property list as JSON (`propertiesJson`) for the admin panel. In addition, every `integer` or `float` property is written as its own node property named `prop_<name>`:

| Property | Native key |
|---|---|
| `price` | `prop_price` |
| `stock M` | `prop_stock_m` |

Names are lowercased, and runs of characters other than a-z and 0-9 become one underscore. String properties are not stored natively.

- A value sent as text for a numeric type, such as `"89"` for a `float`, is converted to a number when the request is validated. The database never holds a text price for a typed property.
- Re-saving a node without a numeric property removes its native key, so a removed price stops matching price queries.
- The code is in `ai_core_backend/numeric_properties.py` and the save query in `neo4j_client.py`.

## Product queries

`neo4j_client.find_products(graph_id, ...)` answers questions such as "jackets under 120 dollars":

| Argument | Meaning |
|---|---|
| `category` | Category name, case-insensitive (`"jackets"` matches `Jackets`). Omit for all categories. |
| `max_price` | Strictly less than. A $120 jacket is not "under 120". Omit for no limit. |
| `sort` | `price_asc` (default) or `price_desc`. Anything else raises `ValueError`. |
| `limit` | Default 50. |

It returns dicts with `id`, `name`, `category` and `price`. The core of the query:

```cypher
MATCH (p:GraphNode {catalogId: $graphId, entityType: "Product"})
      -[:RELATES_TO {key: "BELONGS_TO"}]->(c:GraphNode {catalogId: $graphId})
WHERE ($category IS NULL OR toLower(c.name) = toLower($category))
  AND ($maxPrice IS NULL OR p[$priceKey] < $maxPrice)
RETURN p.id, p.name, c.name AS category, p[$priceKey] AS price
ORDER BY price ASC, name
```

- It is scoped to one catalog through `catalogId`.
- Products without a numeric price never match a price limit, because the comparison with a missing value is not true.
- The query assumes the clothes catalog conventions: node type `Product`, category edge key `BELONGS_TO` and a property named `price`.
- The `currency` property is not checked. Everything in the demo data is USD.

## Migrating older text prices

Graphs saved before typed properties have prices stored as text, without a type. The migration converts them.

```bash
cd ai-core-backend
uv run python -m ai_core_backend.migrate price:float stock:integer
```

Arguments are `name:type` pairs, where type is `float` or `integer`. For every node that has a listed property stored as text, it:

1. parses the value, accepting plain numbers, surrounding spaces and a leading `$` (`"19"`, `"$24.50"`, `" 30 "`);
2. rewrites the JSON entry with the type and numeric value;
3. writes the native `prop_<name>` value.

A value that can't be parsed, such as `"N/A"`, `""`, `"cheap"`, `"nan"` or `"1,299.50"`, is skipped and printed at the end with its node id and catalog id. It is left exactly as it was. Thousands separators are rejected on purpose, because `"29,99"` could be a European decimal.

The migration is idempotent: values already converted are skipped, so it can be run again after fixing the reported values by hand. Run it against the database named by `NEO4J_URI`, `NEO4J_USER` and `NEO4J_PASSWORD`.

From code, call `migrate.migrate_numeric_properties({"price": "float"}, catalog_id=None)`. It returns a report with `nodes_scanned`, `values_migrated` and `bad_values`. Passing a `catalog_id` limits it to one catalog.

Newly seeded graphs already contain typed numbers, so the migration is only needed for data saved earlier.

## Tests

| File | Needs Neo4j | Covers |
|---|---|---|
| `tests/test_numeric_properties.py` | No | Key naming, text-to-number conversion, bad values, idempotence |
| `tests/integration/test_numeric_queries.py` | Yes | Jackets under 120, strict boundary, numeric rather than text ordering, sorting, missing prices, catalog scoping, re-save clearing, migration with a bad value, running the migration twice, the seeded clothes catalog |

Integration tests only run when `TEST_NEO4J_URI` is set, so a plain `pytest` never touches a real database. Use a throwaway instance:

```bash
docker run -d --name salesbar-test-neo4j -p 17687:7687 \
  -e NEO4J_AUTH=neo4j/testpassword neo4j:5-community
cd ai-core-backend
TEST_NEO4J_URI=bolt://localhost:17687 uv run pytest tests/integration
docker rm -f salesbar-test-neo4j
```

`TEST_NEO4J_USER` and `TEST_NEO4J_PASSWORD` override the defaults (`neo4j` / `testpassword`). Tests create graphs whose names start with `itest-` and delete them afterwards.
