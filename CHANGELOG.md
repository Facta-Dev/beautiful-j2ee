# Changelog

All notable changes to this project are listed here. Versions follow
[Semantic Versioning](https://semver.org/), and the version lives in
`.claude-plugin/plugin.json`.

## 2026-12-14

### Changed

- The sibling registry now reads the twenty-one-companion series: the README's
  "one of" line and Siblings section, and the routing rule's 1:n section,
  were updated from fifteen/eighteen to twenty-one implementations, adding
  [`beautiful-devops-cli`](https://github.com/Facta-Dev/beautiful-devops-cli),
  [`beautiful-devops-mobile`](https://github.com/Facta-Dev/beautiful-devops-mobile)
  and [`beautiful-devops-extension`](https://github.com/Facta-Dev/beautiful-devops-extension)
  to the list. (The companion sweep also normalized the eval-runner grader
  front matter to the `focus` enum the installed CLI accepts: `trace`.)
- Established the changelog convention: every change to this repository ships
  a dated entry here in the same change; README.md carries the synthesis and
  link.

### Added

- The agent kit gains
  [`robustness-reviewer`](.claude/agents/backend/robustness-reviewer.md), a
  Facta-Dev customization of the ei2 agents package `aap-robustness` (robustness
  and fault tolerance methodology, [https://facta.dev/products/ei2](https://facta.dev/products/ei2),
  MIT): the maturity ladder and the four failure seams (effects, hangs,
  recovery, containment) re-anchored to `PLAYBOOK_JAVA_J2EE.md`, with the
  `j2ee-review` report shape and provenance in
  [.claude/agents/backend/CREDITS.md](.claude/agents/backend/CREDITS.md).

## [Unreleased]

## [0.1.2] - 2026-12-14

Released with this date's content: see the details below.


- Added an Open Code Review (`ocr`) pre-pass to the `review` skill: `ocr delegate preview|rule` selects the reviewable files and seeds the rule set, and a native `ocr review --model <tier>` pass can fold its line-level findings into the verdict.
- Added [`beautiful-devops`](https://github.com/Facta-Dev/beautiful-devops) as the fifteenth implementation; the series now reads fifteen implementations in the README and routing rule. The kit count stays thirteen.

- Added [`beautiful-mcp`](https://github.com/Facta-Dev/beautiful-mcp) as the fourteenth implementation; the series now reads fourteen implementations in the README and routing rule. The kit count stays thirteen.

- Documented the pre-code design contract ([`PLAYBOOK_BLUEPRINT.md`](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_BLUEPRINT.md)) in the routing rule and README; corrected the series count to thirteen.

### Added

- **Three skills for J2EE / Jakarta EE 11.** `j2ee-best-practices` steers new
  backend code toward Maven modules that enforce the
  domain/application/adapters/presentation layers, CDI constructor injection,
  JTA use-case transactions, JPA/Hibernate with optimistic locking,
  schema-level tenant isolation with PostgreSQL RLS, the transactional outbox
  and JMS, JAX-RS with DTOs and the platform error envelope, Jakarta Security
  and MicroProfile config/observability. `j2ee-review` reviews a resource, use
  case, adapter, module graph, outbox/JMS path, migration, security/tenant
  change or diff and ranks architecture and transaction/tenant contracts
  first. `j2ee-port` ports Spring Boot, Java EE 8 (`javax.*`), EJB/JSF or a
  legacy servlet app to Jakarta EE 11.
- **A drop-in Checkstyle config.** `lints/checkstyle.xml` pins naming,
  imports, braces, line length, magic numbers, TODO comments, string equality
  and utility-class rules; the README documents the SpotBugs gate.
- **A self-checking Java example and proof gates.** `examples/minimal/` compiles
  with `javac` and runs its own assertions; `scripts/check-build.sh` runs it.
  `scripts/check-lints.sh` runs Checkstyle on the clean control and the
  violation harness, with a visible SKIP when the tool is absent.
- **A validator and a test suite.** `scripts/check-skill.py` checks
  frontmatter, links, eval cases and the plugin manifests; the offline
  `scripts/check-examples.py` balances every Java block; `tests/` covers the
  validator, wording, lints config and gates.
- **A worked review.** `examples/review-widget.md` shows the report shape and
  the transaction/tenant-first ranking on a small widget endpoint.

[Unreleased]: https://github.com/Facta-Dev/beautiful-j2ee/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/Facta-Dev/beautiful-j2ee/compare/v0.1.1...v0.1.2
