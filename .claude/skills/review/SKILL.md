---
name: "review"
description: "Java / Jakarta EE workflow for the <app> template: review."
division: backend
---

# <app> review skill

## Deterministic pre-pass (Open Code Review)

Before walking the checklist, let `ocr` decide *what* to review and seed the
rule set:

1. `ocr delegate preview --format json` lists the reviewable files, the
   excluded files and the reason; review every reviewable file.
2. `ocr delegate rule --format json <path...>` returns the base rule group per
   language; treat it as the minimum bar under this skill's categories.
3. For a deeper pass, `ocr review --audience agent --format json --model <tier>`
   runs OCR's native pipeline over the same diff; fold its critical/high
   findings into the verdict.

Delegation is LLM-free. Native review reuses the Claude Code endpoint when
`ANTHROPIC_BASE_URL` and `ANTHROPIC_AUTH_TOKEN` are set, and takes the model
from `--model`. If `ocr` is not on `PATH`, note it and continue with the
checklist. A critical/high finding from either mode is a BLOCK.

## When to Activate
Activate when the request is to review a Java/Jakarta EE change: a JAX-RS resource, a use case, a JPA adapter, a migration, a module boundary or a diff. Do not activate for a pure documentation edit or a dependency bump with no behavior change.

## Core Principles
- The use case owns the JTA transaction; the resource is thin.
- Entities never cross the API; DTOs are records with validation.
- Every query carries the tenant predicate; `tenant_id` + RLS are the second line.
- The outbox row commits with the domain row; every async effect is idempotent.
- The error envelope is the platform's; no stack trace or SQL leaks.

## Rules
- Every finding cites file and line, the rule and the smallest fix.
- A broken transaction/tenant contract is CRITICAL or HIGH.
- A `CHECKSTYLE:OFF`/`@SuppressFBWarnings` without a reason is a finding.
- No fabricated gate result: run `mvn verify`, Checkstyle and the two-tenant tests or say you did not.
- The review ends with a gate status and a verdict.

## Research References
| Claim | Source | Year | Link |
|---|---|---|---|
| Jakarta EE 11 is the current platform | Jakarta EE specification | 2026 | https://jakarta.ee/specifications/ |
| MicroProfile Config ordinals | MicroProfile Config spec | 2026 | https://microprofile.io/ |

## Output Format
Severity-ranked findings, then gate status, then APPROVE/WARN/BLOCK. One finding per line: `file:line — rule — fix`.
