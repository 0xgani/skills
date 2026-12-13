---
name: deslop-codebase
description: Turn a vibe-coded prototype into a Markdown roadmap for rebuilding the app from scratch. Use when someone wants to extract existing features, workflows, commands, REST endpoints, and key code blocks without changing the app.
---

# Deslop Codebase

Document what the prototype does so someone rebuilding it can understand and verify one feature at a time. Stop once the roadmap is complete.

## Stay within scope

- Inspect the project read-only. Read command definitions and route registrations without running project scripts, starting services, calling APIs, or changing data. Use any supplied runtime observations as additional evidence.
- Describe existing behavior and leave design decisions to the person rebuilding the app. Do not design new architecture, schemas, migrations, API contracts, or permissions. Do not write tests, fix the prototype, or start the rebuild.

## Deliver the roadmap

- By default, save the roadmap as `REBUILD-ROADMAP.md` in the project root. Use a different path if the user specifies one. This is the only file you may change.
- If the user asks for chat-only output or no file changes, return the full roadmap in chat and write nothing.
- If the target exists and the user has not explicitly authorized overwriting it, use the first available numbered filename in the same directory, such as `REBUILD-ROADMAP-2.md`.
- After saving, briefly summarize the main features in chat and link to the file you wrote.

## Trace the prototype

1. Identify the project or subset the user wants covered. Find its entry points in navigation, route mounts, command registrations, package scripts, job schedules, and integration handlers. Include non-UI features such as imports, scheduled work, and webhooks.
2. Follow each main action from its trigger through the relevant code to the visible result and side effects. Check how identity, permissions, validation, and state affect the outcome. Name existing data stores or records touched when useful, without reproducing or inferring a schema.
3. Cross-check the flows against the entry points. Look for handlers without a UI, client calls without matching handlers, disabled features, stubs, and mock data. Treat docs and tests as clues. Flag conflicting evidence, suspected bugs, and missing checks for human review instead of turning them into requirements.

## Write the roadmap

Start with a short description of the product and the scope inspected. Group related entry points by user goal. Give each main feature a numbered heading. List prerequisites first and briefly explain the dependencies that justify the order.

For each feature, include the applicable details below. Cite source locations for routes, commands, and rules so the human can trace them. Replace sensitive values with clearly marked placeholders throughout the report.

- **Flow** — Who initiates it, what must already be true, the steps, the observable outcome, and any important state changes, business rules, or failure cases.
- **REST API** — Record the actual HTTP method and full mounted path, access requirements, meaningful inputs, success response, and observed errors or status codes. Distinguish incoming routes from outbound calls. Describe other interfaces in their native terms.
- **Commands and events** — Show exact invocations, relevant flags, inputs and outputs, or job and event triggers with their effects. List shared setup, run, build, and test commands once, separately from product features. Identify the working directory when it matters.
- **Key code blocks** — Point to the relevant `path:line` and symbol for each important rule or transition. Explain its effect in plain language. Use fenced blocks for commands or short source excerpts when they clarify a rule. Never generate replacement code.
- **Human checks** — Give a concrete action and expected result grounded in the source. Include an edge case or denied action where supported. Mark anything that needs runtime confirmation.

End with unresolved questions and any gaps in coverage. Distinguish what the code shows, what was observed at runtime, and what remains uncertain. Never claim a flow was exercised based on static inspection alone.
