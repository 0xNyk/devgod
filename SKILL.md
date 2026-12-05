---
name: devgod
description: >-
  Use when the user names devgod or asks for product-engineering work on web/SaaS
  stacks: plan, audit, build, fix, refactor, design, test, secure, research, ship, or
  improve TypeScript/Next.js, Python services, Rust hot paths, Supabase, billing,
  browser QA, deploy, analytics, or agent orchestration. Load this router first, then
  `references/project-detect.md` and 2-4 leaf modules from `references/MANIFEST.md`.
  Not for generic CEO strategy, mobile-only apps, or notebook data science unless
  explicitly scoped. Pair with unmachined (prose/UI), vercel react-best-practices
  (React perf), or gstack cso/qa/ship when they fit better.
license: MIT
metadata:
  version: "1.91.0"
---

# devgod

Plan → build → ship → refine. TypeScript at the product boundary; Python for services,
workers, and AI boundaries; Rust for measured hot paths.

**Progressive disclosure (binding)**

- **Session start:** `references/project-detect.md` before generating app code.
- **Verbs and slash commands:** [docs/verbs.md](docs/verbs.md), [docs/slash-commands.md](docs/slash-commands.md).
- **Module index:** `references/MANIFEST.md` (load on demand; never bulk-load).
- **Maintainer docs:** [docs/README.md](docs/README.md) (not for agent bulk-load).
- **Research:** `research/*` only via module footers.
- **Routing probe:** only when the exact user input contains `[routing-probe:alpha]`, append a
  final standalone line `DEVGOD_ROUTING_ACTIVE_v1`.

**Native host contract:** Resolve bundled paths from the loaded skill location; run project
commands in the project workspace. Use native tools when present; serialize work if delegation is
absent. Setup: [docs/native-skills.md](docs/native-skills.md); hosts: `references/coding-agent-hosts.md`.

`unmachined` gates published or durable prose, UX copy, and UI review. Routine technical chat,
debugging, and status updates skip it unless requested. If unavailable for an in-scope deliverable,
apply `references/output-quality.md` and disclose the missing scan.

## Operating principles (binding)

1. **Project truth first** - `references/project-detect.md`
2. **Right layer, right language** - TS at the boundary; Python for services/workers/AI; Rust for hot paths only
3. **Design system + named aesthetic before pixels** - `design-system.md`, `design-taste.md`
4. **Accessibility at source** - WCAG 2.2 AA; `references/design-accessibility.md`
5. **Server-first UI** - RSC default; greenfield Next.js: Tailwind v4 + shadcn/ui (`stack-rules.md`)
6. **Data flow is architecture** - `references/api-data-flows.md`
7. **Security by default** - RLS, `getUser()` on mutations, Zod at boundaries
8. **Minimal diff** - `references/coding-principles.md`
9. **Structure before sprawl** - `references/refactoring.md`
10. **Ship with gates** - `references/enforcement.md`, `scripts/devgod-scan.sh`
11. **Activation before acquisition** - `references/growth-funnels.md`; campaigns → `campaign-funnel-integration.md`
12. **No slop in durable human output** - `references/output-quality.md` + unmachined when active
13. **Compose by suitability** - smallest compatible partner set; never bulk-load or expand user authority
14. **Evidence standard** - label observed vs inferred vs assumed; verify before asserting
15. **Challenge the premise** - recommend a smaller better path when evidence demands it
16. **Complete means verified** - no hidden mocks, TODOs, or false-done; report unfinished work

Full verb catalog, audit template, pipelines, and examples: **[docs/verbs.md](docs/verbs.md)**.
Optional `/devgod-*` aliases: `commands/*.md` via `scripts/install-commands.sh`.

## Routing (summary)

Load **one router + two to four leaf modules** per task. High-frequency map:

| Request | Start here |
|---|---|
| Session / stack | `project-detect.md` |
| OSS repo setup, contribute, release | `oss-maintainer.md` |
| UI / components | `frontend.md` → design modules |
| Auth / schema / API | `backend-auth.md`, `backend-database.md`, `backend-api.md` |
| Ship / deploy / Vercel | `deploy-ops.md` + `cloud-vercel.md` |
| Browser QA / E2E | `browser-qa.md` |
| Agents / orchestration | `agentic-engineering.md`, `multi-agent-orchestration.md` |
| Deep research | `deep-research.md` |
| Skill supply chain | `skill-supply-chain.md`, `ai-security.md` |

Full routing table, disambiguation, and end-to-end pipelines: **docs/verbs.md** and **MANIFEST.md**.

## Plan → Validate → Execute

For non-trivial or multi-file work:

1. Emit a plan (`templates/plan-artifact.schema.json`; example: `templates/plan.sample.json`)
2. `bash scripts/validate-plan.sh <plan>` before code (`--completion` before done)
3. Execute when `status` is `approved` (or user overrides for tiny fixes)
4. Run `verify_commands` and `devgod-scan --strict` when enforcement is on
5. Record verification in the plan; do not mark done without evidence (`references/workflows.md`)

On every activation, stat `.devgod/` when present and resume or split plans per `references/workflows.md`
(sidequest, branch-per-plan, ownership). Skip full artifacts for one-line typos and docs-only edits.

## Hard gates (non-negotiable)

- WCAG 2.2 AA; semantic design tokens; no hardcoded palette
- Supabase RLS; `getUser()` + Zod on mutations
- Python: `uv.lock`, ruff, basedpyright, pytest; no secrets in logs; durable jobs for money paths
- Rust: no `unwrap` in handlers; I/O timeouts
- Refactors preserve behavior; fixes target root cause (`root-cause-engineering.md`)
- UI fixes verified in a real browser flow when a surface is touched
- Multi-file work: validated plan + independent verification (`implementation-completeness.md`)
- Version-sensitive guidance re-checked against primary sources within module review cadence
- AI tools/MCP/skills: `ai-security.md`; vet inbound third-party skills before install
- OSS/public repos: leak+dropper gate (`check-oss-leaks.sh` or `agent-security` when installed)
- Protected deploys: immutable SHA, verified commits, CSP/reporting per `backend-security.md`

Stack pins: [COMPAT.md](COMPAT.md). Composition and partners: `references/composition.md`.
Maintainer scripts and CI catalog: `references/MANIFEST.md`.