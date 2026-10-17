# Seed Data

On startup the backend saves every graph in `SEED_GRAPHS` into Neo4j, but only when the database holds no saved graphs. `SEED_GRAPHS` is built from the catalog definition ([[Catalog Definition]]) and the product CSV.

## Source files

| File | Role |
|---|---|
| `data/clothes/catalog.yaml` | Mapping and rules |
| `products.csv` | 56 demo products: 14 each of T-shirts, jeans, jackets, shoes |
| `products.md` | Data dictionary for the CSV; not loaded by code |

If the catalog or the CSV is missing, nothing is seeded and the backend still starts.

## CSV columns

| Column | Meaning |
|---|---|
| `id` | Unique id: TS (T-shirt), JE (jeans), JA (jacket), SH (shoes) |
| `name` | Unique product name |
| `category` | Display category |
| `image_type` | Which drawing to use: tshirt, jeans, jacket, shoes |
| `brand` | Brand name |
| `price`, `currency` | Number and currency code |
| `colour` | One colour word |
| `fit` | skinny, slim, regular, straight, relaxed, wide or oversized. Empty means not recorded |
| `season` | summer, winter, spring_autumn or all_season. Empty means not recorded |
| `materials` | Fabrics separated by `\|`. Empty means unknown |
| `flags` | Claims such as waterproof, organic_cotton, vegan, recycled, separated by `\|` |
| `free_from` | Safety claims such as nickel_free, latex_free, separated by `\|` |
| `sizes_in_stock` | `size:count` pairs separated by `\|`. Count 0 means sold out. Tops use S to XL, jeans W30 to W36, shoes EU40 to EU45 |
| `description` | One sentence used for the embedding |
| `image_url`, `product_url` | Image path and product page path (placeholders) |

## Resulting graph

Graph name: **Clothes Catalog**, 123 nodes and 597 edges.

| Node type | Count | Role |
|---|---|---|
| Product | 56 | product |
| Colour | 15 | attribute |
| Material | 13 | attribute |
| Size | 12 | attribute |
| Fit | 7 | attribute |
| Season | 4 | attribute |
| Brand | 6 | brand |
| Category | 4 | category |
| Feature | 4 | attribute |
| Restriction | 2 | restriction |

| Relationship key | Label | Count |
|---|---|---|
| `AVAILABLE_IN` | is available in | 224 |
| `MADE_OF` | is made of | 74 |
| `BELONGS_TO` | belongs to | 56 |
| `IS_MADE_BY` | is made by | 56 |
| `COMES_IN` | comes in | 56 |
| `SUITED_TO` | is suited to | 55 |
| `HAS_FIT` | has fit | 40 |
| `HAS_FEATURE` | has feature | 24 |
| `IS_FREE_FROM` | is free from | 12 |

### Product properties

| Property | Type | Notes |
|---|---|---|
| `sku` | string | The CSV `id` |
| `price` | float | |
| `currency` | string | |
| `colour`, `fit`, `season`, `materials`, `flags`, `free from` | string | Joined with commas; omitted when empty |
| `image url`, `product url` | string | |

### Stock

Stock is a property of the `AVAILABLE_IN` edge from a product to a size: `stock` (integer). A sold-out size keeps its edge with `stock = 0`, so sold out is explicit. A size a product doesn't come in has no edge. Stock is not duplicated on the product node, so it is not part of the product's embedding text; search reads it live from the edge.

## Things to know

- **Catalog id.** Every seeded node gets a `catalogId` equal to the saved graph's id, so the clothes catalog can be searched alone. See [[Backend API]].

- **Unknown materials.** TS14, JE14, JA14 and SH14 have no `MADE_OF` edges and no `materials` property. A filter must treat missing material data as unsafe for material exclusions.
- **Seeding is first-run only.** It is skipped when any saved graph exists. To reseed, clear the database or save a changed catalog under a new name.
- **Embeddings are not generated at seed time.** After seeding, open the graph in the admin panel and run "Generate embeddings" (needs `OPENROUTER_API_KEY`) before search returns results.
- **Layout.** Products are placed in rows of eight and attribute nodes above them by type. Use auto-arrange in the admin panel for a cleaner view.

## Test traps in the demo data

- Wool: TS04, TS12, JE06, JA03, JA06, JA07, SH05.
- Sold out in a popular size: TS10 (M), JE10 (all), JE12 (W32), JA12 (M), SH10 (EU42).
- Just over a common budget: JA13 ($121, over $120), JA04 ($139).
- Near-identical pairs with different materials: TS02/TS03 (organic vs blend), JA02/JA03 (plain vs wool lining).
- Missing material data: TS14, JE14, JA14, SH14.

Running query check: "waterproof jacket, size M, no wool, under $120" has exactly three exact matches: Trail Shell Jacket (JA01), Storm Rider Rain Jacket (JA02), Coast Rain Mac (JA05). Near matches: Alpine Rain Jacket (no M in stock), Harbor Rain Jacket ($1 over). Ruled out: JA03 and JA07 (wool), JA14 (material unknown), JA04 ($19 over).
