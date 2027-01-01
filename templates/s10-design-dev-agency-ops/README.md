# S10 — Design & Dev Agency Ops (`设计开发外包工作室`)

Zero-config design and development agency workflow and five-layer RSI company blueprint covering lead intake through milestone billing and portfolio case studies for **LemonBoss v2.7.0** (macOS 13+ desktop, local-first BYO).

[Download LemonBoss for macOS](https://boss.lemonai.ai/download/?utm_source=github&utm_medium=community&utm_campaign=202701_rsi_templates&utm_content=s10_readme_download&utm_term=en) · [Read the S05/S06/S10 Guide](https://boss.lemonai.ai/guides/industry-templates-s05-s10/?utm_source=github&utm_medium=community&utm_campaign=202701_rsi_templates&utm_content=s10_readme_guide&utm_term=en)

## Artifacts in This Folder

| File / Folder | Template ID | Schema | Description |
| --- | --- | --- | --- |
| `agency-ops-boss.lbtemplate` | `official/agency-ops-boss` | v1 (`pipeline`) | Standalone execution workflow (14 files, `artifact_only`) |
| `company-agency-ops.lbtemplate` | `official/company-agency-ops` | v2 (`company`) | RSI company blueprint with AI Chief of Staff & Business Review Coach (15 files) |
| `boss-template.pipeline.json` | `official/agency-ops-boss` | v1 | Readable manifest snapshot extracted from `agency-ops-boss.lbtemplate` |
| `pipeline.json` | `agency-ops-boss` | v1 | Readable pipeline graph snapshot extracted from `agency-ops-boss.lbtemplate` |
| `boss-template.company.json` | `official/company-agency-ops` | v2 | Readable company manifest snapshot extracted from `company-agency-ops.lbtemplate` |

## Roles (5 Execution + 2 Control Plane)

Execution pipeline (`official/agency-ops-boss`):

1. **`lead-qualifier`** — Scores new inquiries and drafts structured scope-clarification checklists.
2. **`estimator`** — Builds effort ranges, quote drafts, and payment milestones held for owner sign-off.
3. **`project-manager`** — Tracks active milestones, blockers, and weekly client reports (`0 17 * * 5`).
4. **`account-manager`** — Drafts client acceptance checklists and payment reminders held for owner sign-off.
5. **`case-writer`** — Distills finished engagements into anonymized portfolio case studies and estimation lessons.

Company control plane (`official/company-agency-ops`, read-only over execution logs):

- **AI Chief of Staff** (`official/bot-ceo-l4`)
- **Business Review Coach** (`official/bot-meta-l5`)

## Workflow Stages & Mandatory Approval Gates

`lead-intake` → **`estimate-proposal` (mandatory)** → `milestone-tracking` → **`acceptance-and-billing` (mandatory)** → `case-study-wrap`

- **Automated local actions:** `lead.score`, `design.draft`, `draft.generate`, `artifact.verify`, `queue.update`, `metrics.collect`
- **Always require human approval:** `outreach.send`, `pricing_or_policy.change`, `publish.external`, `billing.refund`, `budget.override`
- **Default daily budget limit:** `$20/day`
- **Optional connectors (all disabled by default):** `feishu` (internal notifications), `stripe` (read invoice status)

## Day-1 Local Artifacts

- `artifacts/day1-lead-clarification-checklist.md`
- `artifacts/day1-quote-proposal-template.md`
- `artifacts/day1-milestone-billing-draft.md`

*(Upstream v2.7.0 Day-1 drafts contain bilingual Chinese/English sections for immediate local review.)*

## Attribution & One-Click Share

- **Author / Maintainer:** LemonBoss Team (`hexdocom`) · **Scenario ID:** `S10` · **License:** `lemonboss-free-v1` (docs: MIT)
- **Shareable Install Link:** [boss.lemonai.ai/download (S10 referral)](https://boss.lemonai.ai/download/?utm_source=referral&utm_medium=referral&utm_campaign=202701_rsi_templates&utm_content=s10_referral_download&utm_term=en)
- **Shareable Guide Link:** [S05/S06/S10 Guide (S10 referral)](https://boss.lemonai.ai/guides/industry-templates-s05-s10/?utm_source=referral&utm_medium=referral&utm_campaign=202701_rsi_templates&utm_content=s10_referral_guide&utm_term=en)

```markdown
S10 Design & Dev Agency Ops blueprint for LemonBoss v2.7.0 (macOS 13+, local-first BYO): 5 roles, mandatory quote & acceptance approval gates, inspectable JSON snapshots.
Download: https://boss.lemonai.ai/download/?utm_source=referral&utm_medium=referral&utm_campaign=202701_rsi_templates&utm_content=s10_referral_download&utm_term=en
```

## How to Use

1. **Recommended (one-click in app):** Open LemonBoss v2.7.0 on macOS → **Explore** → select **Design & Dev Agency Ops (S10)** → confirm the permission checklist and local workspace folder.
2. **Local inspection & diffing:**
   ```bash
   unzip -l agency-ops-boss.lbtemplate
   unzip -l company-agency-ops.lbtemplate
   ```
   Review `boss-template.pipeline.json`, `pipeline.json`, and `boss-template.company.json` directly in this folder to audit roles, queues, connectors, and approval gates. External unsigned `.lbtemplate` archives are blocked by LemonBoss v2.7.0's Ed25519 security policy (`UNSIGNED_PACKAGE`) and are provided here for transparent auditing and customization reference — use **Explore** (`bundled_official`) in the desktop app for instant one-click launch.
