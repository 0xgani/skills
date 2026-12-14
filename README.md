# Coding Agent Skills

A collection of skills that help coding agents with focused software development tasks. The collection will grow as new skills are added.

## Available skills

### [Rebuild Roadmap](rebuild-roadmap/SKILL.md)

Create a backend specification that an engineer can use with any language or framework. Each feature explains who can perform an operation, which business rules apply, and what changes in storage. The roadmap links those rules to the database schema and HTTP endpoints, with example requests and responses. It also covers background jobs and external integrations.

The skill inspects the project read-only and writes a single Markdown document. It leaves out frontend details, source paths, and framework setup.

After installing the skill, ask your coding agent to document the whole backend or a single feature.

> Use `$rebuild-roadmap` to document this backend so I can rebuild it from scratch.

> Use `$rebuild-roadmap` for checkout only. Include payment webhooks, failed payments, and what gets stored in each case.

## License

[MIT](LICENSE) © 2026 [Gani](https://github.com/0xgani)
