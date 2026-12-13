# Rebuild Roadmap

[Rebuild Roadmap](rebuild-roadmap/SKILL.md) is a coding agent skill for rebuilding a project from scratch. It’s especially useful when a vibe-coded prototype has features worth keeping, but the codebase is full of AI slop.

The skill reads the existing code and writes `REBUILD-ROADMAP.md` in the project root. It puts prerequisites first so you can rebuild and verify one feature at a time. Each feature includes the relevant workflows, API endpoints, commands, source references, and manual checks.

The skill flags suspected bugs, mock data, and unfinished features for review so you can decide what to carry forward. It leaves the application untouched and stops once the roadmap is ready.

## Usage

With the skill installed, open the project you want to rebuild and ask your coding agent:

> Use $rebuild-roadmap to document this project so I can rebuild it from scratch.

You can also focus on one part of the project:

> Use $rebuild-roadmap to trace the checkout flow, including payment webhooks and failed payments.

## License

[MIT](LICENSE) © 2026 [Gani](https://github.com/0xgani)
