# Verbs reference

Text invocations (`devgod plan - …`) and **slash commands** (`/devgod-plan`) are equivalent.
Slash reference: [slash-commands.md](slash-commands.md)

| Text | Slash |
|---|---|
| `devgod <task>` | `/devgod` |
| `devgod plan` | `/devgod-plan` |
| `devgod audit` | `/devgod-audit` |
| `devgod fix` | `/devgod-fix` |
| `devgod refactor` | `/devgod-refactor` |
| `devgod ship` | `/devgod-ship` |
| `devgod enforce` | `/devgod-enforce` |
| `devgod research` | `/devgod-research` |
| `devgod research-deep` | `/devgod-research-deep` |
| `devgod research-report` | `/devgod-research-report` |
| `devgod research-add-items` | `/devgod-research-add-items` |
| `devgod research-add-fields` | `/devgod-research-add-fields` |
| `devgod self-improve` | `/devgod-self-improve` |
| `devgod browser` | `/devgod-browser` |
| `devgod qa` | `/devgod-qa` |
| `devgod assure` | `/devgod-assure` |
| `devgod visual` | `/devgod-visual` |
| `devgod launch` | `/devgod-launch` |
| `devgod business` | `/devgod-business` |
| `devgod kpi` | `/devgod-kpi` |
| `devgod memory` | `/devgod-memory` |
| `devgod mcp-audit` | `/devgod-mcp-audit` |

Combine with a task description after the verb or slash command.

## Verbs (agent catalog)

| Invocation | Behavior | Load first |
|---|---|---|
| `devgod <task>` | Plan and build with rules active | project-detect + domain modules |
| `devgod plan <task>` | Architecture + file plan; **no code** until approved | project-detect, system-architecture |
| `devgod audit <target>` | Score against rubrics; report only | domain modules + audit template below |
| `devgod fix <target>` | Audit → atomic repair; browser-verify touched UI flows | same as audit + coding-principles + root-cause-engineering |
| `devgod refactor <target>` | Structure only; preserve behavior | **refactoring.md** (required) |
| `devgod schema <task>` | Database + RLS + migration plan | backend-database |
| `devgod page <task>` | Landing/conversion pipeline | conversion-ui, design-system |
| `devgod design <target>` | Design system + a11y + patterns (motion at need) | design-system, design-accessibility, design-patterns |
| `devgod visual <task>` | Editorial visuals, thumbnails, logos, banners | visual-communication + design-system |
| `devgod api <task>` | API + data flow pipeline | backend-api, api-data-flows |
| `devgod flow <task>` | Cross-service flow plan | api-data-flows |
| `devgod enforce <target>` | CI, pre-commit, scanner setup | enforcement |
| `devgod growth <task>` | Funnel, activation, retention | growth-funnels |
| `devgod agent <task>` | Prompt/spec help | ai-agents |
| `devgod prd <task>` | Requirements into traceable evidence | prd-to-evidence |
| `devgod loop-optimize <target>` | Diagnose and improve an agent prompt or control loop | agentic-engineering + prompt-optimization |
| `devgod orchestrate <goal>` | Bounded multi-agent graph + contract (schema v2) | multi-agent-orchestration + agent-model-selection + agentic-engineering |
| `devgod red-team <target>` | Authorized defensive agent security eval | agent-red-teaming + ai-security |
| `devgod skill-audit <candidate>` | Quarantine and validate skill admission | skill-supply-chain + ai-security |
| `devgod capability-promote <job>` | Reusable capability ownership decision | capability-promotion + skill-authoring + skill-creator |
| `devgod mcp-audit <server>` | MCP identity, tools, and calls | mcp-security + ai-security |
| `devgod incident <target>` | Compromised agent containment and recovery | agent-incident-response + ai-security |
| `devgod memory <target>` | Durable memory governance | agent-memory + agentic-engineering + ai-security |
| `devgod decide <question>` | Bounded engineering deliberation | decision-engineering + domain modules |
| `devgod research <topic>` | Deep-research **outline** | **deep-research.md** |
| `devgod research-deep` | Parallel deep fill → validated JSON | deep-research.md |
| `devgod research-review` | Claim-to-evidence review receipt | deep-research.md |
| `devgod research-report` | Markdown report from results | deep-research.md |
| `devgod research-add-items` | Extend outline items | deep-research.md |
| `devgod research-add-fields` | Extend research dimensions + revalidate | deep-research.md |
| `devgod self-improve` | Audit and optimize devgod itself | skill-authoring, refactoring, workflows |
| `devgod telemetry <target>` | Local privacy-safe quality evidence | devgod-telemetry + skill-behavior-evals |
| `devgod host <target>` | Adapt to the detected coding-agent host | coding-agent-hosts + project-detect |
| `devgod host-detect` | Secret-safe host capability inventory | coding-agent-hosts + host capability scripts |
| `devgod doctor` | Cross-host install identity and eval readiness | coding-agent-hosts + devgod doctor script |
| `devgod hermes <target>` | Hermes-hosted engineering work | hermes-agent-integration + coding-agent-hosts |
| `devgod browser <target>` | Browser evidence + E2E promotion | browser-qa, browser-agent-security, frontend-testing |
| `devgod qa <target>` | Systematic browser/product QA | browser-qa + domain modules |
| `devgod assure <target>` | Full-stack goal and rule tracing | system-assurance + prd-to-evidence |
| `devgod launch <task>` | Launch surfaces → activation → evidence | product-marketing, analytics, GTM |
| `devgod business <goal>` | Business goal → executable product system | product-business-engineering |
| `devgod company-system <target>` | Company policy → controls and software | company-operating-system + product-business-engineering |
| `devgod kpi <goal>` | KPI tree, event contracts, dashboards | product-analytics |
| `devgod ship <target>` | deploy-ops → security → enforcement → gstack /ship | deploy-ops, backend-security, infra-security |
| Commit signing / signed-only deploy | Verified commits and deploy gates | git-signing-deploy, deploy-ops |
| CSP rollout / violation reporting | Headers, report ingestion, promotion | backend-security, observability |
| Public/OSS repository | Maintainer workflow + leak gate | oss-maintainer → check-oss-leaks.sh or agent-security |

Command aliases: `commands/*.md` → `scripts/install-commands.sh`. Codex: `/prompts:devgod-*`. Pipelines: `references/workflows.md`.

## Module routing (high frequency)

Load **1 router + 2-4 leaf modules** max. Full catalog: **`references/MANIFEST.md`**.

| Request | Start here |
|---|---|
| Session / stack detect | `project-detect.md` |
| OSS setup, contribute, release | `oss-maintainer.md` |
| Host capability (Codex, Claude, Hermes, CLI) | `coding-agent-hosts.md` |
| UI / components / forms | `frontend.md` → design-patterns, design-system, design-taste |
| Auth / schema / API / jobs | `backend-auth.md`, `backend-database.md`, `backend-api.md`, `background-jobs.md` |
| Cloud provider depth | `cloud-aws.md`, `cloud-gcp.md`, `cloud-vercel.md`, `cloud-platforms-iac.md` |
| Billing / Stripe | `billing-stripe.md`, `backend-webhooks.md` |
| Browser QA / agent browsing | `browser-qa.md`, `browser-agent-security.md` |
| Agents / orchestration / memory | `agentic-engineering.md`, `multi-agent-orchestration.md`, `agent-memory.md` |
| Deep research | `deep-research.md` |
| Enforcement / CI | `enforcement.md` + `scripts/devgod-scan.sh` |
| PRD / assurance / false-done | `prd-to-evidence.md`, `system-assurance.md`, `implementation-completeness.md` |

**Disambiguation:** "design a schema" → `backend-database`; "design the dashboard" → `design-patterns` + `frontend`; "research X libraries" → `deep-research` (not growth).

## Audit output (`devgod audit`)

```markdown
## devgod audit: [target]
**Modules**: [list]
**Score**: [0-100 or pass/fail per rubric]

### Critical
- [file:line] issue → fix (module)

### Warning
- ...

### Enforcement gaps
- [rule]: recommend script/CI

### Passed
- [brief]
```

## Build modes

### `devgod <task>` (default)

Plan and build with all operating principles active.

```
devgod - build signup with email/password for Next.js + Supabase
devgod - add filterable project list with URL pagination
devgod - implement GDPR delete account and data export
```

### `devgod plan <task>`

Architecture, file list, migrations, data flow - **no code** until you approve.

```
devgod plan - multi-tenant orgs with role-based project access
devgod plan - Stripe subscription billing with entitlements table
```

Use for: >3 files, schema changes, auth/payment flows, greenfield features.

### `devgod audit <target>`

Score against module rubrics. Report with severity. **No edits.**

```
devgod audit - this dashboard page
devgod audit - full stack including enforcement maturity
devgod audit - coding principles of features/billing/
```

Output format: [audit template](#audit-output-devgod-audit) above.

### `devgod fix <target>`

Audit first, then minimal repair in atomic steps.

```
devgod fix - signup form submits but user not logged in after redirect
devgod fix - hardcoded colors in components/settings/
```

### `devgod refactor <target>`

Structure-only change. Preserve external behavior. Load `references/refactoring.md`.

```
devgod refactor - extract shared Zod schemas from auth actions
devgod refactor - thin this skill SKILL.md; progressive disclosure
devgod refactor - split fat Server Action into use-case + repo
```

Safety loop: green baseline → one structural step → green → commit.

## Domain verbs

| Verb | Routes to | Example |
|---|---|---|
| `devgod schema` | backend-database, backend-auth | `devgod schema - comments with threading and RLS` |
| `devgod page` | conversion-ui, design-system, seo | `devgod page - B2B API product landing` |
| `devgod design` | design-system, design-accessibility, design-patterns | `devgod design - audit this settings UI` |
| `devgod research` | deep-research | `devgod research - background job systems for Next SaaS` |
| `devgod research-deep` | deep-research | After outline confirmed |
| `devgod research-report` | deep-research | After results/*.json validated |
| `devgod api` | backend-api, api-data-flows, typescript | `devgod api - Server Action for project create` |
| `devgod flow` | api-data-flows, system-architecture | `devgod flow - dashboard calling Rust aggregation service` |
| `devgod enforce` | enforcement, templates/ | `devgod enforce - set up CI for this repo` |
| `devgod growth` | growth-funnels, conversion-ui | `devgod growth - improve trial-to-paid conversion` |
| `devgod agent` | ai-agents, skill-authoring | `devgod agent - best prompt for Supabase auth in Cursor` |
| `devgod ship` | deploy-ops, backend-security, enforcement | `devgod ship - production readiness` |
| `devgod browser` | browser-qa, frontend-testing | `devgod browser - test signup on mobile and desktop` |
| `devgod launch` | product-marketing, analytics, GTM, QA | `devgod launch - technical SaaS release` |
| `devgod business` | product-business-engineering | `devgod business - implement hybrid pricing and PQL handoff` |
| `devgod kpi` | product-analytics | `devgod kpi - usage AI product` |
| `devgod prd` | prd-to-evidence | `devgod prd - resumable coding agent` |
| `devgod loop-optimize` | agentic-engineering + prompt-optimization | `devgod loop-optimize - coding agent` |
| `devgod red-team` | agent-red-teaming + ai-security | `devgod red-team - coding agent fixture` |
| `devgod decide` | decision-engineering + domain modules | `devgod decide - monorepo or polyrepo` |
| `devgod memory` | agent-memory + agentic-engineering + ai-security | `devgod memory - user preference store` |
| `devgod mcp-audit` | mcp-security + ai-security | `devgod mcp-audit - remote orders server` |

## Routing disambiguation

| You say | devgod routes to |
|---|---|
| "design a **database schema**" | `backend-database` |
| "design the **dashboard UI**" | `design-patterns` + `frontend` |
| "design **tokens**" | `design-system` |

## End-to-end flows

Multi-module pipelines:

| Task | Module chain |
|---|---|
| New UI feature | design-system → design-patterns → frontend → frontend-streaming |
| New form / auth | design-patterns → frontend → backend-auth → backend-database |
| Stripe billing | billing-stripe → backend-webhooks → backend-database → cso |
| Ship to production | deploy-ops → backend-security → enforcement → gstack /ship |
| Launch landing | seo-metadata → conversion-ui → growth-funnels |
| Multi-locale | frontend-i18n → seo-metadata → conversion-ui |
| File uploads | backend-storage → backend-api → backend-testing |
| EU privacy | compliance-privacy → backend-security → backend-testing |
| Turbo monorepo | architecture-monorepo → enforcement |
| Greenfield SaaS | system-architecture → architecture → design-system → backend-database → backend-auth → enforcement → growth-funnels → frontend |
| Deep research decision | deep-research outline → deep → report → plan (no code until pick) |

## Composition examples

Stack skills explicitly when needed:

```
devgod page - B2B landing for API product. After build, unmachined audit on hero copy.
```

```
devgod - add Stripe webhook handler. Run gstack /cso before merge.
```

```
devgod audit - performance on /dashboard. Apply react-best-practices after.
```

```
devgod research - compare Inngest vs Trigger.dev vs BullMQ for this SaaS
# then research-deep → research-report → plan chosen option
```

## Verify commands (include in prompts)

Agents should run checks before declaring done:

```bash
npm run typecheck
npm run lint:ci
npm run devgod:scan -- --strict
npm run test:unit
supabase test db # if RLS tests exist
```

See [ai-agents.md](../references/ai-agents.md) for the four-part spec template.

## Loop recipes

See [slash-commands.md](slash-commands.md) and `references/workflows.md`.

| Verb / command | Purpose |
|---|---|
| `/devgod-loop-agent` | Outer loop with budgets + maker/checker |
| `/devgod-loop-verify` | Until typecheck/lint/scan green |
| `/devgod-loop-ci` | Watch GitHub CI |
| `/devgod-loop-ship` | Until ship checklist green |
