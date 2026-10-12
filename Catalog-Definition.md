# Catalog Definition

A catalog definition tells the loader how a product file becomes a graph, and records the rules the search pipeline needs: node roles, relationship names, constraint classes and phrases. The clothes demo lives at `data/clothes/catalog.yaml`.

The loader is `ai-core-backend/src/ai_core_backend/catalog.py`. It validates the file and raises `ValueError` on any inconsistency, so a broken definition fails at startup of the seed step rather than producing a half-built graph.

## Top-level keys

| Key | Purpose |
|---|---|
| `name` | Name of the graph that is saved. Saving a graph with an existing name updates it in place. |
| `source` | `file` (path relative to the catalog file) and `format` (`csv`). |
| `product` | How a row becomes the product node. |
| `node_types` | Every node type and its role. |
| `relationships` | Stable relationship names with display labels and endpoint types. |
| `columns` | How each CSV column becomes attribute nodes and edges. |
| `constraints` | Which node types and properties are safety or soft constraints. |
| `synonyms` | Phrases the rules parser maps onto a node. |

## `product`

```yaml
product:
  node_type: Product
  name_column: name
  id_column: id
  description_column: description
  properties:
    - {column: price, name: price, type: float}
```

`properties` lists CSV columns stored as typed properties on the product node (`string`, `integer` or `float`). Empty cells are skipped.

## `node_types` and roles

```yaml
node_types:
  Product: {role: product}
  Brand: {role: brand}
  Material: {role: attribute}
  Restriction: {role: restriction}
```

| Role | Meaning |
|---|---|
| `product` | The thing being searched. Exactly one node type must have this role. |
| `brand` | The maker or label. |
| `category` | A product grouping. |
| `attribute` | What a product is made of or comes in (Material, Colour, Size, Fit, Season, Feature). |
| `restriction` | What a shopper can exclude for safety or health. |

## `relationships`

```yaml
relationships:
  IS_MADE_BY: {label: is made by, from: Product, to: Brand}
```

The key (`IS_MADE_BY`) is the stable name. It is stored on the edge as `key`. The `label` is the display text shown in the admin panel and stored as the edge's `relationship`. `from` and `to` must be declared node types.

The clothes demo defines `BELONGS_TO`, `IS_MADE_BY`, `MADE_OF`, `COMES_IN`, `AVAILABLE_IN`, `HAS_FIT`, `SUITED_TO`, `HAS_FEATURE` and `IS_FREE_FROM`.

## `columns`

```yaml
columns:
  materials: {node_type: Material, relationship: MADE_OF, separator: "|", as_property: materials}
  free_from: {node_type: Restriction, relationship: IS_FREE_FROM, separator: "|", strip_suffix: _free}
  sizes_in_stock: {node_type: Size, relationship: AVAILABLE_IN, separator: "|", counts: true, edge_property: stock}
```

| Option | Effect |
|---|---|
| `node_type`, `relationship` | Required. The node type to create and the relationship that links the product to it. |
| `separator` | Splits a cell into several values, one edge each. |
| `as_property` | Also writes the values onto the product as a text property of that name. This helps embeddings, which only see a node's own attributes. |
| `strip_suffix` | Removes a suffix from the value before naming the node (`nickel_free` becomes "Nickel"). |
| `counts` | Cell holds `label:count` pairs. Each pair becomes an edge to the `label` node, including pairs with count `0`. |
| `edge_property` | With `counts`, the name of the integer property that holds the count on each edge (`stock`). |

Node display names replace `_` with a space and title-case lowercase values. Values that already contain capitals (`XL`, `EU42`) are kept as they are.

An empty cell creates no edge. For materials this is how "unknown" is represented.

## `constraints`

```yaml
constraints:
  safety:
    node_types: [Material, Restriction]
  soft:
    node_types: [Size, Colour, Brand, Fit, Season, Feature]
    properties: [price]
```

- **safety**: never relaxed. A product must satisfy these even in a near match.
- **soft**: may be missed by a near match (for example one size short, or a dollar over budget).

Category is intentionally in neither class because it defines the product scope. These lists are consumed by the filter and the relaxation ladder, which are not part of this repository yet.

## `synonyms`

```yaml
synonyms:
  - phrases: [no wool, wool free, without wool]
    exclude: {node_type: Material, value: wool}
  - phrases: [nickel free, nickel-free]
    require: {node_type: Restriction, value: nickel_free}
```

Each entry maps one or more phrases to a target node, with either `require` or `exclude`. `value` is the raw CSV value, before `strip_suffix`.

## Adding a catalog

1. Create `data/<catalog>/catalog.yaml` and a source CSV.
2. Point `SEED_CATALOG` at the file (see [[Configuration]]).
3. Start the backend with an empty database; see [[Seed Data]].
