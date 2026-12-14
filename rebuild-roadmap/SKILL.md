---
name: rebuild-roadmap
description: Create a single-file, anti-slop, stack-independent Markdown roadmap for rebuilding an existing (or vibe-coded) backend from scratch. Preserves real business intent, domain invariants, phased build order, readable Markdown HTTP contracts, and an explicit fix/simplify/drop audit without anchoring the reader to legacy schema or prototype slop.
---

# Rebuild Roadmap

Write one human-readable, anti-slop backend rebuild roadmap for an engineer who may choose any language, database, or framework. Preserve real business intent, domain invariants, math, and edge cases while exposing and discarding prototype slop (leaky schemas, dead code, redundant abstractions, and accidental bugs).

## Choose the mode

- **Clean-slate rebuild (default):** Focus on business intent, a conceptual domain model, clean HTTP contracts, and an explicit list of old-app defects and quirks *not* to copy.
- **Compatibility mode (opt-in only):** Use only when the user explicitly requires drop-in wire compatibility for existing external clients or direct migration/restore from existing databases or backups. Add a concise **Legacy Compatibility Appendix** for exact legacy storage constraints and wire quirks instead of polluting the main design.

## Inspect the project privately

- Work read-only. Do not run project scripts, start services, call APIs, or change data. Use supplied runtime observations as additional evidence.
- Read setup docs, package scripts, and dev seed scripts so you can tell the engineer how to boot and explore the existing app locally (dev/sample accounts only; never include real secrets or personal data).
- Inventory all backend capabilities within scope: HTTP routes, internal operations, access policies, CLI commands, scheduled/lazy jobs, imports/exports, and external integrations.
- Cross-check entry points against callers. Separate active capabilities from unreachable code, no-caller operations, stubs, and mock data.
- Trace each operation through authentication, authorization, validation, calculations, state transitions, persistence, atomicity, concurrency, and error handling.
- Check client code privately to find intended business rules. If only the client enforces a rule, record it under **Must fix** in Section 8 and state that the backend does not enforce it.
- Separate **business intent** from **implementation accidents**. Never present an accidental bug, floating-point quirk, or vibe-coded schema flaw as a requirement.
- Distinguish implemented behavior from tests, docs, stubs, and runtime observations. Never invent runtime behavior. Redact real credentials, tokens, private keys, and personal details with clear placeholders.

## Write without slop

- Write like a senior engineer handing a clean design brief to a teammate, not an automated audit dump. Every line must earn its place.
- Use active voice, named actors, one instruction per step, and short sentences (aim for under 25 words). Split complex conditions into bullet lists or short tables.
- Use one term per domain concept and define technical terms at first use.
- State shared rules once and link to them. Never repeat boilerplate across sections.
- Include concrete worked examples for pricing, date/time boundaries, rounding, revenue splits, inventory valuation, and accounting entries (show inputs, calculation order, units, precision, and result).
- Put a clear warning before every destructive operation or destructive HTTP example, naming what changes permanently.
- State the static-inspection basis **once** in Section 2 (and once at the top of Section 6). Only tag individual examples as static vs. captured when the document mixes both.
- Never pad simple CRUD into verbose subsections, never duplicate giant JSON payloads for minor variants, and never emit meta-disclaimers or prose-standard compliance footnotes.

## Keep the roadmap stack-independent

- Describe business behavior, invariants, and consistency guarantees in plain language without prescribing a database engine, framework, locking syntax, or new architecture.
- Exclude frontend internals (components, client state, styling, page layouts, translation files). Let Section 1's live-app walkthrough cover UI feel instead.
- Omit source paths, line numbers, code symbols, code excerpts, and framework conventions everywhere **except** the single "Run the reference app" quick-start box in Section 1.
- Preserve exact permission keys, status/enum names, and HTTP paths where they clarify the domain contract, without leaking internal parameter names or raw stack traces.

## Organize the roadmap

Write **one** portable Markdown file. Start with a 1-paragraph product summary and a **2-level Table of Contents** (sections and feature/resource groups only — never list every individual operation or endpoint in the TOC). Omit inapplicable sections for feature-scoped requests.

1. **Start here: run the reference app** — Give the minimal local setup, start, and sample-seed commands (dev-only demo logins if present in the repo, clearly marked development-only) plus a 10–15 minute guided walkthrough of 4–6 end-to-end flows to click through. Remind the reader to use the live prototype for UX intuition and this roadmap for invisible rules, math, and boundaries.
2. **Product overview and build plan** — Cover capabilities, actors, scope, glossary, and inspection basis (stated once). Include:
   - **Phased build plan:** Group existing features into 3–4 dependency-ordered vertical slices (Phase 1 core usable loop → later phases → optional add-ons) with a small Mermaid dependency flowchart and a phase table showing what each phase unlocks end-to-end.
   - **Core lifecycles:** Walk through 3–5 end-to-end backend journeys (5–8 numbered steps each) showing how operations connect across modules.
3. **Domain model and data invariants** — Replace raw legacy database schemas with a clean conceptual model (see below).
4. **Access control and security model** — Describe authentication, session lifecycle, authorization model, ownership/resource boundaries, and read-only/lockout gates. Flag over-engineered permission sprawl as simplification candidates in Section 8.
5. **Business rules and feature workflows** — Start with **Shared domain rules** (currencies, precision, numbering, timezones, quotas, immutability, concurrency invariants), then group active features by business goal (see two-tier rules below). Quarantine dead/zero-caller operations in Section 8.
6. **HTTP reference** — Document all active incoming backend endpoints in readable Markdown (see anti-bloat HTTP rules below), including routes outside the main API prefix and webhooks.
7. **Background operations and external integrations** — Cover triggers, schedules, timezones, duplicate/retry handling, failure effects, and external dependencies (purpose, auth, payloads, failure impact). Explicitly list **confirmed absences** (e.g., no cron, no queue, no email/payment gateway) so the rebuilder does not invent scope.
8. **Anti-slop audit: fix, simplify, and drop** — Group findings by concrete rebuild action and explain the business impact of each:
   - **Must fix:** Security and authorization gaps, concurrency/atomicity races, pricing/accounting/math defects, client-only rules that must move to the backend, and fragile backup/upgrade paths.
   - **Simplify:** Over-engineered permissions, redundant states/config blobs, duplicated mechanisms, and inconsistent wire conventions.
   - **Drop:** Implemented operations with no known caller, unreachable branches, stubs, and unused flags/fields/env vars.
   - **Verify at runtime:** Behaviors static inspection could not prove.

### Describe the domain model (no legacy schema dumps)

Do **not** transcribe vibe-coded database tables, raw SQL column types, missing foreign keys, or accidental JSON blobs. Instead:

- Draw one conceptual **Mermaid `erDiagram`** showing core domain entities and their real cardinalities (omit technical clutter like counters or temporary helper tables unless central to a rule).
- Group entities by business area. For each entity, describe concisely:
  - What one record represents and its lifecycle (active/inactive, soft-delete, or append-only immutable).
  - Essential attributes, natural identifiers/uniqueness rules, and required links to other entities.
  - Snapshot or freezing rules (values copied at a lifecycle transition so later edits do not alter history).
  - Hard data invariants: monetary units and precision, timezone/calendar semantics, retention/expiry, and baseline seed concepts required on a fresh install.
- Only include exact legacy table/column definitions if **Compatibility mode** was explicitly requested.

### Describe business rules and operations (two-tier depth)

Match detail to complexity so hard logic gets full rigor and routine CRUD stays compact:

- **Tier 1 — Simple CRUD, lookups, toggles, and profile edits:** Summarize all routine operations within a feature in one compact table:

  | Operation | Access | Key validation & rules | Permanent effects | Endpoint / trigger |
  |---|---|---|---|---|

- **Tier 2 — Stateful, financial, security-critical, or multi-step operations:** Give a dedicated subheading using only the bullets that apply:
  - **Purpose and access:** Goal, actor, required permissions, and precondition state.
  - **Workflow & rules:** Numbered sequence from trigger to result, defaults, limits, and worked examples for non-trivial calculations.
  - **State transitions:** Compact table (initial state → trigger → resulting state) at the feature level when multiple operations share a lifecycle.
  - **Outcomes & effects:** Table pairing each success, denial, and failure condition with its business result, persistent side effects (created/updated/reversed records, audit events, notifications), transaction/concurrency guarantees, and recovery/next action.
  - **Verification:** Concrete test scenarios (inputs → expected result, state changes, and denied edge cases) for every non-trivial rule.

Flag known defects inline right where a rule appears (e.g., `*(old-app defect — see [Section 8](#8-anti-slop-audit-fix-simplify-and-drop))*`) and state the intended business behavior clearly. Describe CLI or operator-facing commands only when they are real product/operator tools (exact flags, inputs, exit behavior, and destructive warnings).

### Describe HTTP contracts in readable Markdown

Keep all HTTP contracts in human-readable Markdown (do not switch to OpenAPI YAML), while keeping them tight and scannable:

1. **Document shared conventions once:** Put auth transport, standard request/response headers (`Host`, `Authorization`, `Content-Type`, `Cache-Control`, security headers), pagination rules, empty collection envelope, and shared error responses (`400`, `401`, `403`, `404`, `413`, `422`, `500`) in one shared subsection at the start of Section 6.
2. **Omit repeated headers:** Inside per-endpoint `http` blocks, include only the request/status line, endpoint-specific headers (such as `X-Device-Key`, `Location`, `Content-Disposition`, `Set-Cookie`), and body.
3. **Skip fenced blocks for bodyless requests:** If a request has no body and no custom headers, write it as a single inline line (e.g., `` `GET /api/v1/cars?status=available&page=1` ``) instead of a fenced block.
4. **Inline trivial JSON responses:** Put one-line bodies like `{ "data": null }`, `{ "data": [] }`, or `{ "data": { "id": 14 } }` directly in the endpoint's status table instead of creating a fenced block for each one.
5. **Deduplicate large payloads:** Show each resource's full canonical JSON payload once (typically on `GET /:id` or in a short resource-shape block for that group). On list, create, or permission-restricted variants, link to the canonical shape and state only added, omitted, or permission-gated fields.
6. **Use full `http` blocks where they help:** Always show valid, indented JSON/form bodies (no comments or ellipses) for non-trivial POST/PUT payloads, rich responses, redirects, file downloads (headers + binary description), and endpoint-specific errors.
7. **Clean-slate vs. compatibility:** In clean-slate mode, present consistent contracts and note legacy wire quirks (mismatched date formats, wrong status codes, doc mismatches) in Section 8. In compatibility mode, document exact legacy quirks verbatim.

## Review and deliver

- Reconcile all active entry points, business rules, domain invariants, and HTTP routes against each other. Verify that every complex rule has a worked example or verification scenario, every dead operation is moved to Section 8, and every inline defect tag links cleanly to Section 8.
- Scan for bloat: remove repeated headers, redundant JSON copies, repetitive static-inspection tags, legacy SQL column dumps (unless Compatibility mode), and remaining source-code details outside Section 1's quick-start box.
- Verify all internal links, destructive warnings, and redactions.
- Save **only** `REBUILD-ROADMAP.md` in the project root unless the user specifies another path. For chat-only output, return the roadmap in chat and write nothing.
- Overwrite an existing file only with explicit authorization; otherwise pick the first available numbered filename (`REBUILD-ROADMAP-2.md`, etc.).
- After saving, briefly summarize the phased build plan and key Section 8 findings in chat and link to the file. Stop after delivery — do not implement the rebuild or write tests.
