---
name: rebuild-roadmap
description: Create a Markdown roadmap for rebuilding an existing software project from scratch. Use when someone wants to document workflows, outcomes, commands, REST requests and responses, and key source references without changing the project.
---

# Rebuild Roadmap

Write one Markdown guide for the developer who will rebuild the application. Make each operation easy to understand and verify on its own.

## Stay within scope

- Inspect the project read-only. Read command definitions and route registrations without running project scripts, starting services, calling APIs, or changing data. Use any supplied runtime observations as additional evidence.
- Describe existing behavior and leave design decisions to the person rebuilding the app. Do not design new architecture, schemas, migrations, API contracts, or permissions. Do not write tests, fix the prototype, or start the rebuild.

## Deliver the roadmap

- By default, save the roadmap as `REBUILD-ROADMAP.md` in the project root. Use a different path if the user specifies one. This is the only file you may change.
- If the user asks for chat-only output or no file changes, return the full roadmap in chat and write nothing.
- If the target exists, overwrite it only with explicit authorization. Without that authorization, select the first available numbered filename in the same directory, such as `REBUILD-ROADMAP-2.md`.
- After saving, briefly summarize the main features in chat and link to the file you wrote.

## Trace the prototype

1. Identify the requested scope. Inventory screens, mounted routes, commands, package scripts, imports, scheduled jobs, webhooks, and other integrations.
2. Follow each trigger to every distinct outcome. Trace access checks, validation, state changes, early returns, and error handling. Follow the result to the caller to see what the user receives.
3. For HTTP, inspect middleware, handlers, serializers, response wrappers, and shared error mappings. Compare the server output with what the client displays.
4. Cross-check entry points and callers. Identify unmatched calls, handlers without a UI, disabled features, stubs, and mock data. Treat tests and documentation as clues. Flag conflicts, suspected bugs, and missing checks for review.

Distinguish source-derived behavior, supplied runtime observations, and unknowns. Never claim that static inspection exercised a flow. If evidence is incomplete, state what is missing at the affected step. Never invent a result. Replace sensitive values with clearly marked placeholders throughout.

## Write for the reader

Apply [ASD-STE100 Issue 9](https://www.asd-ste100.org/assets/files/ASD-STE100_ISSUE9.pdf) to the English prose.

- Use complete sentences and active voice. Name the actor. Give one instruction per step.
- Limit procedural sentences to 20 words and descriptive sentences to 25 words. Split complex conditions into lists.
- Use one term for each concept. Define technical terms at first use. Check approved meanings, parts of speech, and forms against the STE dictionary when available. Apply the rules for technical nouns and verbs.
- Preserve exact identifiers, commands, field names, and quoted application messages. Keep them distinct from explanatory prose.
- Use numbered steps for sequences and short tables for comparisons. Split dense paragraphs and wide tables into smaller sections. Keep the details that affect behavior.

Give every source reference the full path from the repository root, the line or range, and the symbol when available. For example, use `web/src/server/actions/parts.ts:49` — `buyStockAction`. Repeat the full path even in tables and consecutive citations. Never use path aliases, implicit base directories, shortened paths, or standalone line numbers.

## Organize the roadmap

1. Describe the product, the inspected scope, and the evidence available. Add a linked table of contents for all sections, features, and operations. Include a glossary for recurring domain terms.
2. List prerequisites in dependency order. Explain why each dependency matters. Give shared setup, run, build, and test commands once. Specify the working directory. Put a clear warning before any destructive command or action.
3. Group features by user goal. Number each feature and give each operation its own descriptive subheading.
4. Put the REST API reference after the features. Link each relevant operation directly to its endpoint examples. Use unique link targets even when headings repeat.
5. End with unresolved questions and gaps in coverage. Identify what requires runtime confirmation.

### Document each operation

Use the following order. Omit sections that do not apply. Combine outcomes, effects, state transitions, and checks when they describe the same cases. Give each condition once and link to details elsewhere.

- **Purpose and access** — Explain the goal, actor, required state, and exact permissions.
- **Workflow** — Describe the main sequence from trigger and inputs to the visible result. Put alternative paths under possible outcomes. Show exact commands and flags in fenced blocks. Explain their outputs. For jobs and events, explain the schedule or trigger and effects. Describe other interfaces in their native terms.
- **Business rules** — Explain the rules in plain language. Give worked examples for calculations, pricing, dates, and accounting. Show the inputs, calculation, and result, including units and rounding where relevant. Use a table for state transitions with the initial state, condition, and resulting state.
- **Possible outcomes** — Cover every identifiable success, alternative, denial, and failure. For each condition, explain the visible result, return value, and next available action. Quote exact messages when available, including confirmations, warnings, validation errors, notifications, and empty states.
- **Effects** — Tie changes to the outcome that causes them. Identify affected records, notifications, and audit entries. Explain what persists or rolls back on failure. Keep separate conditions visible even when they produce the same message.
- **API reference** — Link to the relevant method and full mounted path. Distinguish direct application calls from HTTP requests.
- **Verification** — Pair each condition and a concrete action with its expected result. Include edge cases and denied actions. Reuse the outcomes table if it already gives these checks.
- **Sources** — Finish with references for the entry point, important rules, and transitions. Label each reference by what it explains. Use short fenced source excerpts only when helpful. Never generate replacement code.

### Document each REST operation

Separate incoming endpoints from outbound calls. Include routes outside the main API prefix. Give each method and full mounted path its own heading. Nest the request and response examples under that heading.

1. State authentication, permissions, required headers, path and query parameters, and body fields. Explain required and optional inputs, defaults, limits, and validation.
2. Show a complete request in a fenced `http` block. Include the request line, relevant headers, and body when applicable. Explain which request inputs, permissions, or record states cause each alternative.
3. Map **every supported condition** to its status, response, and effects. Include failures from shared handlers. Distinguish different results with the same status. List every known error code and message.
4. Give each distinct response its own fenced `http` block, including successes, redirects, and errors. Include the status line, relevant headers, and actual body structure. Show identical shared responses once and link directly to them from each affected endpoint.
5. Show empty and populated collections, pagination metadata, partial results, and permission-dependent fields where supported. Distinguish omitted fields, explicit `null`, and an empty body. For redirects, show the destination. For downloads, show the headers and describe the binary content outside the block.
6. Cite the route, handler, and code that determines the response. Label examples derived from source separately from supplied captures.

Use the actual media type. Preserve wrappers, nesting, and field types. Use representative values consistently across requests and responses. For JSON, show valid, indented documents without comments, ellipses, or field lists. If part of a response is unknown, label the example as partial and explain the gap.

## Review before delivery

- Reconcile the entry point inventory with the guide. Check each outcome against its condition, effects, and verification step.
- Match every REST operation to a request and every response variant to an example or an explicit evidence gap. Check that shared examples apply to each linked route.
- Verify navigation links, full source paths, line numbers, and redactions. Move implementation details that interrupt a workflow to its sources.
- Review sentence lengths, terminology, and readability. Disclose any incomplete ASD-STE100 review, including an unavailable dictionary. Do not claim full compliance without verification.

Stop after delivery. Do not start the rebuild.
