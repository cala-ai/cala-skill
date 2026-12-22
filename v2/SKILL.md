---
name: cala-v2
description: >-
  Verified, sourced facts about real-world entities and how they connect —
  companies, people, investors, funding rounds, M&A, laws, regulations,
  sanctions, countries and places, industries, products, financial metrics,
  macro indicators, FX rates — through Cala's v2 MCP server (ask, catalog_*,
  entity_search, entity_lookup, entity_query). Every value carries a source
  and date. Use when a task needs to: filter or discover entities by exact
  criteria; read an entity's attributes and relationships by name or
  identifier (LEI, CIK, …); get financial or macro figures as latest-sourced
  values or history; or get recent facts where training recall is stale —
  for research (due diligence, competitor mapping) or structured output
  (tables, lists). Returns typed JSON, not web pages; prefer over web search
  or scraping for verified entity facts. Not for opinions, live ticks (price
  this second, weather, scores), or facts already in context.
compatibility: Requires a Cala API key (console.cala.ai/api-keys) and internet access.
metadata:
  version: "1.1.0"
  homepage: https://cala.ai
  docs: https://docs.cala.ai
  console: https://console.cala.ai/api-keys
  mcp: https://api.cala.ai/mcp/v2
  llms.txt: https://docs.cala.ai/llms.txt
---

# Cala — the knowledge layer for AI agents (MCP v2)

Cala is a knowledge graph of the world's public data: named entities, their attributes, the relationships between them, and time-stamped observations — every value carrying a source and date. Query it instead of scraping the web.

This skill assumes the Cala v2 tools are loaded (their schemas carry the params and body shapes). It covers what the schemas can't: which tool to reach for, the read discipline, and how to fail.

## Access

**MCP (preferred):** connect to `https://api.cala.ai/mcp/v2` with your API key, then call the tools directly. It is its own server: the v1 URL (`https://api.cala.ai/mcp/`) serves different tools. If the v2 tools (`ask`, `catalog_namespaces`, `catalog_types`, `entity_query`) are not in your context, the server is not configured — **halt** and send the user to `https://docs.cala.ai/integrations/mcp`.

**REST (fallback):** base URL `https://api.cala.ai/v2`, header `X-API-KEY: <key>`. Endpoints: `POST /ask`, `GET /catalog/namespaces`, `GET /catalog/types`, `GET /entities/search`, `POST /entities/lookup`, `POST /entities/query`. Get a key at `https://console.cala.ai/api-keys`.

## Pick the right tool

```
Filter / list / "find all X where Y"?           → catalog_types → entity_query
Open-ended "what", "who", "explain"?            → ask
Want a table but can't state exact filters?     → ask (format: "structured")
Have a name, want the entity (an ID)?           → entity_search
Have an identifier (LEI, CIK, …)?               → entity_lookup
Have an ID, want attributes, links or history?  → entity_lookup
Don't know which types or attributes exist?     → catalog_namespaces → catalog_types
```

**Go structured.** `entity_query` and `entity_lookup` cost far fewer tokens and behave more predictably than `ask`. When you can state the answer as exact conditions on one type, take the structured path; reach for `ask` only for genuinely open-ended questions.

## Schema first — `catalog_namespaces` → `catalog_types`

`entity_query` and `entity_lookup` accept only the public attribute names the catalog returns — **don't guess them**. Catalog calls are free: check a type's schema once, then reuse it.

- `catalog_namespaces` — browse Entity Types by topic (`finance`, `geography`, …).
- `catalog_types` — for each type: its identifiers (`lei`, `cik`, …), its attributes with their `data_type`, `enum_values` for enums, and for links (`entity` attributes) their `target_types` and `qualifiers`. Pass `details: true` for what each attribute means.

## `entity_query` — structured filter

Finds every entity of one type (subtypes included) that matches **all** the `where` conditions. `where` is an object keyed by attribute name, the same shape as a list's `where` keyed by its attribute.

- Operators: `eq` · `in` (any of a list) · `gt` `gte` `lt` `lte` for numbers and dates (`YYYY-MM-DD`). Strings, enums and links reject ranges.
- **Match a specific linked entity** by ID. Resolve names with `entity_search` first. An entity's own `name` filters with `eq` or `in`.
- **Exact, case-sensitive.** `active` does not match `ACTIVE`; take enum values from `catalog_types`.
- **Same link vs. any link.** Conditions inside one relationship object match the same link (`{"corporate_event": {"eq": "<id>", "role": {"eq": "ACQUIRER"}}}`); to require links that may differ, give the attribute a list of objects (`{"employee": [{"role": {"eq": "CEO"}}, {"role": {"eq": "CTO"}}]}`).
- **Filter parents by linked type.** On a Language, top-level `"where": {"spoken_in": {"entity_type": {"eq": "Country"}}}` keeps Languages with at least one country link. The first page can still include other links. A list's own `where` filters the links returned.
- `select` picks the attributes that come back — omitted, none. Every result always carries its identity (`id`, `entity_type`, `name`) at the top level, whatever `select` asks. Results come in pages: pass `next_cursor` as `cursor` with the same `entity_type` and filters.

```
{"entity_type": "Company", "where": {"operational_status": {"eq": "ACTIVE"}, "industry": {"in": ["<industry ID>"]}}, "select": ["founding_date", "employee_count"]}
{"entity_type": "Company", "where": {"employee_count": {"gte": 100, "lt": 1000}, "founding_date": {"gte": "2020-01-01"}}, "limit": 20}
```

Returns `results` (`{id, entity_type, name, attributes}`) and `next_cursor`. Feed IDs to `entity_lookup` to go deeper.

## Named entities — `entity_search` / `entity_lookup`

**Resolve a name to an entity** with `entity_search` (fuzzy name → ID; each hit carries `name`, `entity_type`, `description` — use the description to pick; a metric also carries `cadence` and `unit`, which tell apart the metrics of one name such as the several "Revenue" ones; pass `"entity_type": ["Person"]` to narrow the search to people).

**Read it** with `entity_lookup`, by internal ID or by an identifier listed in `catalog_types` (`{"lei": "..."}`). Pass a list of up to 100 to read them in one call — batch instead of looping. An identifier can match more than one entity.

- **Select what you need.** Every entity always returns its identity (`id`, `entity_type`, `name`); omitted `select` returns only that. Select identifiers to read them.
- **Links** (relationships) come back as pages of links, each with the linked entity's `id`, `entity_type` and `name`, a metric's `cadence` and `unit`, and its qualifiers: `{"list": "employee", "limit": 100, "where": {"role": {"eq": "CEO"}}}` filters and sizes the page; continue with `cursor`.
- **Filter linked types** in the list's `where` for both `entity_lookup` and `entity_query`. For a Language, select `{"list": "spoken_in", "where": {"entity_type": {"eq": "Country"}}}`. For several types use `"entity_type": {"in": ["Country", "DependentTerritory"]}`. The parent stays even if the list is empty. An incompatible type fails the whole lookup, including a batch.
- **Choose types** from the attribute's `target_types` or their subtypes, up to 100 names. The catalog shows one parent. For example, `CellTherapyDrug` also matches `Drug` though its parent is `CellTherapy`. A link matching `DependentTerritory` can display `Country`. Each link appears once even when several types match. IDs, type and qualifiers must all match the same link. Continue in `entity_lookup` with one internal ID, the list's `next_cursor` and the same list filter.
- **Time series** return their latest datapoint; pass `between: [from, to]` for history. They are the latest **sourced** values, not live ticks.
- **Provenance.** Pass `with_sources: true` to get `sources` (name, document URL, date) on every value and link. Preserve them — pass source and date through when you present a fact.

## `ask` — answer with provenance

For open-ended questions, in natural language. `format` picks the shape:

- `natural_language` (default) — markdown prose in `result.content`.
- `structured` — `result.rows` plus `result.schema.columns`; `format_options.schema_hint` pins the columns and their order.

`entities` lists the resolved entities (IDs for drill-down). `with_sources: true` adds the `sources` pool (`id`, `name`, `url`) and `[^<source-id>]` markers after the claims they support — match each marker to `sources[].id` to cite it. `with_reasoning: true` adds how the answer was derived. `depth: "high"` turns on web search — use it only when the standard answer is empty or thin.

## Failure — halt, don't confabulate

On any failure, **halt** and surface it. Never silently fall back to web search, training recall, or memory — that is confabulation dressed as a Cala answer. The user can ask for a fallback explicitly.

- **Unreachable** → halt; point to `https://console.cala.ai/api-keys` and `https://docs.cala.ai/integrations/mcp`.
- **Timeout** (`ask` can take up to 180s; usually the host, not Cala) → retry the same call once, then halt: "raise the MCP client timeout to ~180s and retry."
- **No data** → empty `results`, `entities` or `rows` means no match; a structured `ask` with a one-row `error` column is a fallback answer, not data. Loosen the filters or switch between `entity_query` and `ask`; if still empty, halt.
- **Unknown type, attribute or namespace** → the error lists the valid names: fix the call from it and retry once.
- **`invalid_cursor`** → cursors expire when the graph reloads: start again from the first page.
- **Rate-limited** (HTTP 429) → halt, surface, don't retry.
