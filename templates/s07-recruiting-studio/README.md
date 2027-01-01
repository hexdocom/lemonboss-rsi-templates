# S07 — Recruiting Studio (`猎头工作室`)

Zero-config recruiting studio workflow and five-layer RSI company blueprint with mandatory outreach and candidate-data approval gates for **LemonBoss v2.7.0** (macOS 13+ desktop, local-first BYO).

[Download LemonBoss for macOS](https://boss.lemonai.ai/download/?utm_source=github&utm_medium=community&utm_campaign=202701_rsi_templates&utm_content=s07_readme_download&utm_term=en) · [Read the S07/S08/S09 Guide](https://boss.lemonai.ai/guides/industry-templates-s07-s09/?utm_source=github&utm_medium=community&utm_campaign=202701_rsi_templates&utm_content=s07_readme_guide&utm_term=en)

## Artifacts in This Folder

| File / Folder | Template ID | Schema | Description |
| --- | --- | --- | --- |
| `recruiting-boss.lbtemplate` | `official/recruiting-boss` | v1 (`pipeline`) | Standalone execution workflow (15 files, `artifact_only`) |
| `company-recruiting-studio.lbtemplate` | `official/company-recruiting-studio` | v2 (`company`) | RSI company blueprint with AI Chief of Staff & Business Review Coach (15 files) |
| `boss-template.pipeline.json` | `official/recruiting-boss` | v1 | Readable manifest snapshot extracted from `recruiting-boss.lbtemplate` |
| `pipeline.json` | `recruiting-boss` | v1 | Readable pipeline graph snapshot extracted from `recruiting-boss.lbtemplate` |
| `boss-template.company.json` | `official/company-recruiting-studio` | v2 | Readable company manifest snapshot extracted from `company-recruiting-studio.lbtemplate` |

## Roles (6 Execution + 2 Control Plane)

Execution pipeline (`official/recruiting-boss`):

1. **`jd-analyst`** — Turns hiring briefs into structured talent profiles, rubrics, and search keywords.
2. **`sourcer`** — Collects strictly public or authorized candidate signals with source provenance.
3. **`screener`** — Scores shortlisted profiles against the role rubric with open questions.
4. **`outreach`** — Drafts personalized candidate outreach and compensation notes held for sign-off.
5. **`coordinator`** — Prepares interview schedules and structured feedback sheets held for sign-off.
6. **`analyst`** — Weekly funnel review (`0 18 * * 5`), profile tuning, and deletion-request tracking.

Company control plane (`official/company-recruiting-studio`, read-only over execution logs):

- **AI Chief of Staff** (`official/bot-ceo-l4`)
- **Business Review Coach** (`official/bot-meta-l5`)

## Workflow Stages & Mandatory Approval Gates

`jd-breakdown` → `public-sourcing` → `candidate-screening` → **`outreach-approval` (mandatory)** → **`interview-coordination` (mandatory)** → `talent-review`

- **Automated local actions:** `jd.analyze`, `candidate.source_public`, `candidate.score`, `draft.generate`, `queue.update`, `metrics.collect`
- **Always require human approval:** `outreach.send`, `compensation.communicate`, `candidate_data.retain`, `publish.external`, `budget.override`
- **Compliance guardrail (S07):** Enforced at validation time — auto-executing outreach, compensation communication, or candidate data retention is blocked by LemonBoss's S07 compliance hard gate.
- **Default daily budget limit:** `$18/day`
- **Optional connectors (all disabled by default):** `feishu` (internal notifications), `calendar` (post-approval scheduling)

## Day-1 Local Artifacts

- `artifacts/day1-jd-talent-profile.md`
- `artifacts/day1-outreach-draft-pack.md`
- `artifacts/day1-data-retention-and-deletion.md`

*(Upstream v2.7.0 Day-1 drafts contain bilingual Chinese/English sections for immediate local review.)*

## Attribution & One-Click Share

- **Author / Maintainer:** LemonBoss Team (`hexdocom`) · **Scenario ID:** `S07` · **License:** `lemonboss-free-v1` (docs: MIT)
- **Shareable Install Link:** [boss.lemonai.ai/download (S07 referral)](https://boss.lemonai.ai/download/?utm_source=referral&utm_medium=referral&utm_campaign=202701_rsi_templates&utm_content=s07_referral_download&utm_term=en)
- **Shareable Guide Link:** [S07/S08/S09 Guide (S07 referral)](https://boss.lemonai.ai/guides/industry-templates-s07-s09/?utm_source=referral&utm_medium=referral&utm_campaign=202701_rsi_templates&utm_content=s07_referral_guide&utm_term=en)

```markdown
S07 Recruiting Studio blueprint for LemonBoss v2.7.0 (macOS 13+, local-first BYO): 6 roles, mandatory outreach & candidate-data approval gates, inspectable JSON snapshots.
Download: https://boss.lemonai.ai/download/?utm_source=referral&utm_medium=referral&utm_campaign=202701_rsi_templates&utm_content=s07_referral_download&utm_term=en
```

## How to Use

1. **Recommended (one-click in app):** Open LemonBoss v2.7.0 on macOS → **Explore** → select **Recruiting Studio (S07)** → confirm the permission checklist and local workspace folder.
2. **Local inspection & diffing:**
   ```bash
   unzip -l recruiting-boss.lbtemplate
   unzip -l company-recruiting-studio.lbtemplate
   ```
   Review `boss-template.pipeline.json`, `pipeline.json`, and `boss-template.company.json` directly in this folder to audit roles, queues, connectors, and approval gates. External unsigned `.lbtemplate` archives are blocked by LemonBoss v2.7.0's Ed25519 security policy (`UNSIGNED_PACKAGE`) and are provided here for transparent auditing and customization reference — use **Explore** (`bundled_official`) in the desktop app for instant one-click launch.
