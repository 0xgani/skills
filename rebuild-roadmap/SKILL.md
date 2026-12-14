---
name: rebuild-roadmap
description: Create a stack-independent Markdown specification for rebuilding an existing backend from scratch. Use for a whole project or a single feature when the reader needs business rules, permissions, database schema, REST API contracts, background jobs, and integrations.
---

# Rebuild Roadmap

Write one backend specification for an engineer who knows the business requirements only through this document and may choose any language or framework. Explain what each operation allows, what it returns, and what changes permanently.

## Inspect the project privately

- Work read-only. Do not run project scripts, start services, call APIs, or change data. Use supplied runtime observations as additional evidence.
- Inventory backend capabilities within the requested scope. Inspect registered endpoints, internal operations, access policies, command definitions, package scripts, jobs, events, imports, and integrations. Include capabilities even when no client calls them.
- Cross-check entry points against callers. Flag unmatched calls, disabled features, stubs, mock data, and missing checks. Distinguish unreachable behavior from operations that have no known caller.
- Follow each trigger through authorization, validation, calculations, storage, and response handling. Check shared rules, early exits, transaction boundaries, and error mappings.
- For HTTP, trace the mounted route through middleware, handlers, serializers, response wrappers, and shared error mappings. Compare the actual server contract with caller expectations. Report discrepancies in terms of backend behavior.
- Reconcile schema definitions, migrations, constraints, and actual reads and writes. Check whether a value is stored, computed on demand, or supplied by another system.
- Use client code privately to discover candidate rules. Verify each one against the backend. If only the client checks a business condition, describe the intended rule under gaps and state that the backend does not enforce it. If enforcement is uncertain, say so.
- Distinguish implemented behavior from tests, documentation, stubs, and supplied observations. Describe conflicts and unknowns where they affect a result. Never invent a result or present static inspection as runtime verification. Redact sensitive values with clear placeholders.

Document the existing product. Leave new architecture, schemas, endpoints, permissions, and fixes to the engineer rebuilding it.

## Write for the reader

Apply [ASD-STE100 Issue 9](https://www.asd-ste100.org/assets/files/ASD-STE100_ISSUE9.pdf) to the English prose.

- Use complete sentences and active voice. Name the actor. Give one instruction per step.
- Limit procedural sentences to 20 words and descriptive sentences to 25 words. Split complex conditions into lists.
- Use one term for each concept. Define technical terms at first use. Check approved meanings, parts of speech, and forms against the STE dictionary when available. Apply the rules for technical nouns and verbs.
- Keep exact database identifiers, field names, and HTTP examples separate from explanatory prose. Preserve quoted API messages verbatim, with sensitive values redacted.
- Use numbered steps for sequences and short tables for comparisons. Split dense paragraphs and wide tables into smaller sections. Keep the details that affect behavior.

## Keep the document independent of the original stack

- Use plain language, consistent domain terms, and short examples. Name actors and business events. Describe processing order only when it affects behavior. For example, explain how concurrent purchases affect available stock without prescribing a database locking technique.
- Exclude all frontend details, including screens, page routes, navigation, forms, components, rendering, client state, interaction steps, and display text or translations.
- Omit source citations, repository paths, line numbers, code symbols, framework conventions, code excerpts, replacement code, and setup, build, test, or development commands. Apply this rule throughout, including the overview and gaps.
- Preserve exact permission names, stored identifiers, enum values, and HTTP methods and paths. Explain rejection reasons in the feature's language. Omit raw exception text and internal parameter names.
- Keep protocol details such as cookie attributes, redirect destinations, exact response messages, and server-side locale selection in the HTTP reference only. Include them when verified as part of the external contract.
- State each shared rule once. Link to it from affected operations.
- Put a clear warning before each destructive action, including destructive commands and HTTP examples. Explain which records or resources it can change permanently.

## Organize the roadmap

Start with a short product summary and a linked table of contents covering every section, feature, and operation. Use unique link targets even when headings repeat. For a feature-specific request, include the shared rules, data, and contracts needed to reproduce that feature. Omit inapplicable sections. Distinguish confirmed absence from missing evidence.

1. **Product overview** — Explain capabilities, actors, scope, and the basis for the findings. Include a glossary of recurring domain terms. List shared business prerequisites in dependency order and explain why each matters.
2. **Roles and permissions** — Describe authentication, session lifecycle, authorization, ownership, and access boundaries. Use a role matrix where useful.
3. **Features and business rules** — Group operations by business goal. Number each feature and give each operation a descriptive subheading.
4. **Database schema** — Explain what persists, how records relate, and how they change over time.
5. **REST API and HTTP reference** — Cover all incoming backend endpoints, including webhooks and routes outside the main API prefix.
6. **Background operations** — Describe triggers, schedules, time zones, inputs, effects, retries, duplicate handling, and failure recovery where established.
7. **External integrations** — Describe each dependency's purpose, data exchanged, authentication, outbound calls, callbacks, and failure effects. Link incoming callbacks to the HTTP reference.
8. **Known limitations** — Summarize conflicting rules, missing enforcement, suspected defects, and questions requiring runtime confirmation. Explain the business impact.

### Describe each business operation

Use the following order where applicable. Combine outcomes, transitions, effects, and checks when one table can explain the same cases.

- **Purpose and access** — Identify the goal, actor, exact permissions, and required starting state.
- **Workflow** — Describe the main sequence from trigger to result. Specify required and optional inputs, defaults, and validation limits. Put alternative paths under outcomes.
- **Business rules** — Explain decisions in plain language. Give worked examples for pricing, date calculations, inventory valuation, and accounting where relevant. Show inputs, calculation, and result with units, precision, rounding order, and boundary conditions.
- **State transitions** — Use a table showing the initial state, triggering condition or action, and resulting state.
- **Outcomes** — Cover every identifiable success, alternative, denial, and failure. For each condition, give the return value, business result, and next permitted action or recovery step. Keep separate conditions visible even when they produce the same message.
- **Effects** — Tie created, updated, and deleted records, audit events, and notifications to their outcomes. Specify what commits or rolls back on failure and any guarantees under concurrent or repeated requests.
- **Related contracts** — Link directly to affected schema entries and endpoint examples by method and full mounted path. Identify internal triggers without inventing HTTP endpoints.
- **Verification** — Pair every condition with a concrete action and expected result, including persistent changes, edge cases, and denied actions. Reuse the outcomes table if it already supplies those checks.

For example, express a verified lockout rule as “The fifth consecutive wrong password locks the account for 15 minutes. A correct password clears the failure count before device verification.” Use the inspected project's actual conditions and limits.

For a product's public or operator-facing command-line interface, show exact commands and flags in fenced blocks. Describe inputs, outputs, exit status, and effects where known. For operations invoked through internal scripts or framework tools, describe only the business trigger and behavior. Describe other backend interfaces in their native terms, including the inputs, results, and failure conditions.

### Describe the database schema

Document every in-scope table or collection once, grouped by business area. Give its exact stored name, what one record represents, and links to the operations that maintain it. Include a relationship diagram when it clarifies complex relationships.

Use a field table for each record type.

| Stored field | Type and size or precision | Allows null | Default | Meaning and units |
|---|---|---|---|---|

- Use portable type descriptions with exact storage semantics. Distinguish a missing default from a null default. For document stores, describe optional, nested, and repeated fields.
- Identify primary and foreign keys, reference targets, cardinality, unique and composite constraints, indexes, checks, allowed values, and deletion or cascade rules. Distinguish database constraints from application checks.
- Explain monetary precision, rounding, timestamp semantics, time zones, retention, expiry, and audit history where relevant. Describe atomic changes spanning multiple records under the operation responsible.
- Separate computed results from stored fields. Never infer a column, constraint, or relationship solely from a response field or a naming convention. For incomplete schemas, list the known records and fields and mark unverified details as unknown.

### Describe each HTTP contract

Separate incoming endpoints from outbound calls. Give each method and full mounted path a heading. Place its examples there and link to the business operation and its effects. Document shared rules once and link them to the endpoints where they apply.

1. Specify authentication, permissions, headers, cookies, path and query parameters, and body fields with types, required status, defaults, limits, and validation.
2. Show a complete request in a fenced `http` block. Include the request line, relevant headers, and body when applicable. Explain which inputs, permissions, or record states cause each alternative.
3. Map every supported condition to its status, response, and effects in a compact table. Include failures from shared handlers. Distinguish different results with the same status. List every known error code and message.
4. Give each distinct response its own fenced `http` block, including successes, redirects, and errors. Include the status line, relevant headers, and actual body structure. Show identical shared responses once and link directly to them from each affected endpoint.
5. Show empty and populated collections, pagination metadata, partial results, and permission-dependent fields where supported. Distinguish omitted fields, explicit `null`, and an empty body. For redirects, show the destination. For downloads, show the headers and describe the binary content outside the block.
6. Label examples derived from static inspection separately from supplied runtime captures. If any part is unknown, label the example as partial and explain the gap.

Use the actual media type. Preserve wrappers, nesting, and field types. Use representative values consistently across requests and responses. For JSON, show valid, indented documents without comments, ellipses, or field lists.

## Review and deliver

- Reconcile all entry points with the guide. Check each outcome against its condition, permissions, effects, next action, and verification step.
- Match every HTTP operation to a request and every response variant to an example or an explicit evidence gap. Check that shared examples apply to each linked route.
- Reconcile stored changes with the schema and HTTP examples with the documented inputs and outputs. Check links, redactions, and evidence gaps. Remove remaining frontend and source-level details.
- Review sentence lengths, terminology, and readability. Disclose any incomplete ASD-STE100 review, including an unavailable dictionary. Do not claim full compliance without verification.
- Save only `REBUILD-ROADMAP.md` in the project root unless the user specifies another path. For chat-only output or no file changes, return the full roadmap in chat and write nothing.
- Overwrite an existing target only with explicit authorization. Otherwise choose the first available numbered filename in the same directory, such as `REBUILD-ROADMAP-2.md`.
- After saving, briefly summarize the main capabilities in chat and link to the roadmap. Stop after delivery. Do not implement the rebuild or write tests.
