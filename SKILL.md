---
name: cala
description: >-
  Verified, sourced facts about real-world entities and how they connect —
  companies, people, investors, funding rounds, M&A, laws, regulations,
  sanctions, countries and places, industries, products, financial metrics,
  macro indicators, FX rates. Every value carries a source and date. Use when
  a task needs to: filter or discover entities by criteria; traverse
  relationships (founders, executives, ownership chains, investors,
  jurisdictions, sanctions); look up laws or sanctions; get macro/market/
  financial figures as latest-sourced values or history; or get recent facts
  where training recall is stale — for research (due diligence, competitor
  mapping) or structured output (tables, lists). Returns typed JSON, not web
  pages; prefer over web search or scraping for verified entity facts. Not for
  opinions, live ticks (price this second, weather, scores), or facts already
  in context.
compatibility: Requires a Cala API key (console.cala.ai/api-keys) and internet access.
metadata:
  version: "1.2.2"
  homepage: https://cala.ai
  docs: https://docs.cala.ai
  openapi: https://api.cala.ai/openapi.json
  console: https://console.cala.ai/api-keys
  mcp: https://api.cala.ai/mcp/
  mcp_v2: https://api.cala.ai/mcp/v2
  llms.txt: https://docs.cala.ai/llms.txt
---

# Cala — the knowledge layer for AI agents

Cala is a knowledge graph of the world's public data: named entities, their attributes, the relationships between them, and time-stamped observations — every value carrying a source and date. Query it instead of scraping the web.

This skill assumes the Cala tools are loaded (their schemas carry the params and body shapes). It covers what the schemas can't: which tool to reach for, the query language, the read discipline, and how to fail.

## Access

**MCP (preferred):** each version has its own URL, same API key. A client gets **only** the tools of the URL it connects to.

- **v2** — `https://api.cala.ai/mcp/v2` (better tools; prefer it): `ask`, `catalog_*`, `entity_query`, `entity_search`, `entity_lookup`.
- **v1** — `https://api.cala.ai/mcp/`: `knowledge_*`, `entity_introspection`, `entity_retrieval`, `entity_search`, `entity_lookup`.

Follow the section for the tools you have. With only v1, tell the user once they can add the v2 URL as a separate server. With neither, the server is not configured — **halt** and send the user to `https://docs.cala.ai/integrations/mcp`.

**REST (fallback, v1):** base URL `https://api.cala.ai/v1`, header `X-API-KEY: <key>`. Endpoints mirror the v1 tool names 1:1; spec at `https://api.cala.ai/openapi.json`. Get a key at `https://console.cala.ai/api-keys`.

## v2 tools — `https://api.cala.ai/mcp/v2`

```
Don't know the type or attribute names?  → catalog_namespaces → catalog_types (free)
"Find all X where Y", exact conditions?  → entity_query
Have a name, want the ID?                → entity_search
Have an ID or LEI/CIK/…, want fields?    → entity_lookup
Open-ended, or can't phrase as filters?  → ask (format: "structured" for a table)
```

- **Go structured.** `entity_query` / `entity_lookup` are cheaper and more predictable than `ask`. `ask` with `depth: "high"` adds web search — only when the standard answer is empty or thin.
- **Schema first.** Use only attribute names from `catalog_types`; never guess them.
- **IDs, not names.** Link attributes filter on entity IDs from `entity_search`. Strings are exact and case-sensitive.
- **Filters choose entities, not links.** Selected links come back unfiltered unless the list object has its own `where`.
- **Read lean.** `select` only what you need; batch `entity_lookup` (up to 100 IDs) instead of looping.
- **Provenance.** Pass `with_sources: true` and carry source and date through.

## v1 tools — `https://api.cala.ai/mcp/`

### Pick the right tool

```
Filter / list / "find all X where Y"?          → knowledge_query
Open-ended "what", "who", "explain"?           → knowledge_search
Have a name, want the entity (a seed UUID)?    → entity_search
Have an identifier (LEI, CIK, NCT id, MONDO, HGNC, ROR, UniProt, …)? → entity_lookup
Have a UUID, want a coarse profile?            → entity_retrieval (no body)
Have a UUID, don't know what's queryable?      → entity_introspection
Have a UUID, want specific fields/rels/metrics → entity_introspection → entity_retrieval
```

**Go structured.** `knowledge_query` and a projected `entity_retrieval` cost far fewer tokens and behave more predictably than `knowledge_search`. When you know the shape of the answer, take the structured path; reach for `knowledge_search` only for genuinely open-ended questions.

### `knowledge_query` — structured filter

A dot-notation query language. Read each `.` as one **hop** across the graph: `OpenAI.founded.year` hops the `founded` edge, then reads `year`. Natural variations in field names are interpreted, so write what you mean.

- Operators: `=` exact · `!=` not equal · `>` `<` `<=` `>=` numeric · `,` = **AND** on one field (`investors=Sequoia Capital,Andreessen Horowitz` → backed by **both**, not either).
- Modifiers, in clause order `filters → order_by → limit → return()`:
  - `order_by=field ASC|DESC` — changes **which** records surface, not just their order (default sort is relevance).
  - `limit=N` — cap results.
  - `return(f1, f2, ...)` — project only these fields; cuts token cost.
- Numeric fields may return approximate strings (`"over 100M"`, `"~206,753"`) — synthesize, don't treat as exact.

```
{"input": "OpenAI.founded.year"}
{"input": "startups.location=Spain.funding>10M.order_by=funding DESC.limit=5.return(name, funding, sector)"}
{"input": "companies.investors=Sequoia Capital,Andreessen Horowitz"}
{"input": "companies.sector=climate tech.funding_round.series=A,B.location=Southern Europe.return(name, funding, investors)"}
```

Returns `results` (rows) + `entities` (everything mentioned — locations, people, not 1:1 with rows). Feed entity UUIDs to `entity_retrieval` to go deeper.

### Named entities — `entity_search` / `entity_lookup` → `entity_retrieval`

**Resolve a name to a seed entity** with `entity_search` (fuzzy name → UUID; each hit carries `name`, `entity_type`, `description` — use the description to pick).

**Resolve an external identifier** with `entity_lookup` when you already have an identifier. Exact match (not fuzzy). Pass the scheme as the query param name, its value as the query param value (`GET /entities/lookup?lei=95980020140005017502`) — exactly one param per request. Declared schemes, each a dedicated, uniquely-indexed property: `lei`, `cik`, `rssd_id`, `companies_house_uk_id`, `siren`, `nif`, `nct_id`, `ctis_id`, `eudract_id`, `mondo_id`, `fda_application_id`, `ema_application_id`, `hgnc_id`, `atc_code`, `patent_id`, `pubmed_id`, `ror_id`, `uniprot_id`, `chembl_molecule_id`, `orphanet_id` (`ORPHA:558`, `Orphanet_558` or `558`), `chembl_target_id` (`CHEMBL203`; a group target puts one ID on several proteins, so you get one of them). Returns `entity` (same shape as an `entity_search` hit) or `null`; no match is `entity: null`, not an error — the identifier is external and may simply not resolve to anything. Prefer this over `entity_search` when you have the identifier; use `entity_retrieval` once you have the UUID.

From the seed UUID, `entity_retrieval` reads in two modes:

- **Coarse profile** — no body; default properties only, no relationships or numerical observations.
- **Projection** — a body naming exact `properties`, `relationships`, and `numerical_observations`; the only way to get relationships or time-series, and the leanest read.

**Introspect → project.** The queryable schema varies per entity, so run `entity_introspection` on the seed first — it returns the populated neighborhood (properties, incoming/outgoing relationships, and metric UUIDs). Then project exactly those. Projecting blind wastes round-trips and may request empty edges.

**Relationship shape.** Edges are `UPPER_SNAKE` types with a direction, **traversed** incoming or outgoing. Dozens exist — for example, incoming to a company `FOUNDED` (founders), `IS_CEO_OF` (execs), `IS_DIRECT_OWNER_OF` (investors); outgoing `IS_ULTIMATE_PARENT_OF` (subsidiaries). Introspection is the source of truth for which edges a given entity actually has.

**Observations** (`numerical_observations`) are time-series — financials, macro indicators, FX, positioning — each keyed by a metric UUID from introspection. They are the latest **sourced** values with history, not live ticks.

Every property and relationship carries its **provenance** (`sources`: name, document URL, date). Preserve it — pass source and date through when you present a fact.

### `knowledge_search` — narrative answer with provenance

For open-ended questions. Returns `content` (markdown) plus the provenance chain:

- `explainability[i]` = `{content: "claim", references: [ctx-id, ...]}` — each claim maps to context IDs.
- `context[j]` = source docs, each with `id` and `origins[k].document.url` (citable link) + `origins[k].source.name` (publisher).

To cite a claim: match its `references` to `context[j].id`, then use that context's `origins` URL and publisher. `entities` holds UUIDs for drill-down.

## Failure — halt, don't confabulate

On any failure, **halt** and surface it. Never silently fall back to web search, training recall, or memory — that is confabulation dressed as a Cala answer. The user can ask for a fallback explicitly.

- **Unreachable** → halt; point to `https://console.cala.ai/api-keys` and `https://docs.cala.ai/integrations/mcp`.
- **Timeout** (queries can take up to 180s; usually the host, not Cala) → retry the same call once, then halt: "raise the MCP client timeout to ~180s and retry."
- **No data (v1)** → distinguish `{"results": [], "entities": []}` (no match / too ambiguous) from `{"results": [{"error": "...too complex..."}], "entities": null}` (too complex). Broaden or simplify, or switch to `knowledge_search`; if still empty, halt.
- **No data (v2)** → empty results mean no match; a structured `ask` row with an `error` column is a fallback, not data. Loosen filters or switch tools; if still empty, halt.
- **Unknown name (v2)** → the error lists valid names: fix from it and retry once. `invalid_cursor` → restart from the first page.
- **Rate-limited** (HTTP 429) → halt, surface, don't retry.
