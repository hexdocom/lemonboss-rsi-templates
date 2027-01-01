# S06 — Open-Source Community & Release Ops (`开源社区与发版运营`)

Offline-ready open-source maintainer workflow and five-layer RSI company blueprint for **LemonBoss v2.7.0** (macOS 13+ desktop, local-first BYO).

[Download LemonBoss for macOS](https://boss.lemonai.ai/download/?utm_source=github&utm_medium=community&utm_campaign=202701_rsi_templates&utm_content=s06_readme_download&utm_term=en) · [Read the S05/S06/S10 Guide](https://boss.lemonai.ai/guides/industry-templates-s05-s10/?utm_source=github&utm_medium=community&utm_campaign=202701_rsi_templates&utm_content=s06_readme_guide&utm_term=en)

## Artifacts in This Folder

| File / Folder | Template ID | Schema | Description |
| --- | --- | --- | --- |
| `oss-community-boss.lbtemplate` | `official/oss-community-boss` | v1 (`pipeline`) | Standalone execution workflow (13 files, `artifact_only`) |
| `company-oss-community.lbtemplate` | `official/company-oss-community` | v2 (`company`) | RSI company blueprint with AI Chief of Staff & Business Review Coach (15 files) |
| `boss-template.pipeline.json` | `official/oss-community-boss` | v1 | Readable manifest snapshot extracted from `oss-community-boss.lbtemplate` |
| `pipeline.json` | `oss-community-boss` | v1 | Readable pipeline graph snapshot extracted from `oss-community-boss.lbtemplate` |
| `boss-template.company.json` | `official/company-oss-community` | v2 | Readable company manifest snapshot extracted from `company-oss-community.lbtemplate` |

## Roles (4 Execution + 2 Control Plane)

Execution pipeline (`official/oss-community-boss`):

1. **`triage`** — Issue classification, duplicate checks, reproduction checklists, and severity suggestions.
2. **`docs`** — Plain-language documentation updates, examples, and FAQ drafts.
3. **`release-notes`** — Release notes drafts, upgrade checklists, and maintainer review packets.
4. **`community-steward`** — Weekly community digests (`0 10 * * 1`) and contributor thank-you drafts.

Company control plane (`official/company-oss-community`, read-only over execution logs):

- **AI Chief of Staff** (`official/bot-ceo-l4`)
- **Business Review Coach** (`official/bot-meta-l5`)

## Workflow Stages & Mandatory Approval Gates

`issue-triage` → `docs-sync` → **`release-notes-gate` (mandatory approval)** → `community-digest`

- **Automated local actions:** `ticket.classify`, `draft.generate`, `artifact.verify`, `queue.update`, `metrics.collect`
- **Always require human approval:** `release.publish`, `pricing_or_policy.change`, `community.announcement`, `budget.override`
- **Default daily budget limit:** `$15/day`
- **Optional connectors (all disabled by default):** `github` (read issues/PRs), `discord` (read messages/channels)

## Day-1 Local Artifacts

- `artifacts/day1-issue-triage-checklist.md`
- `artifacts/day1-release-notes-draft.md`
- `artifacts/day1-community-digest.md`

*(Upstream v2.7.0 Day-1 drafts contain bilingual Chinese/English sections for immediate local review.)*

## Attribution & One-Click Share

- **Author / Maintainer:** LemonBoss Team (`hexdocom`) · **Scenario ID:** `S06` · **License:** `lemonboss-free-v1` (docs: MIT)
- **Shareable Install Link:** [boss.lemonai.ai/download (S06 referral)](https://boss.lemonai.ai/download/?utm_source=referral&utm_medium=referral&utm_campaign=202701_rsi_templates&utm_content=s06_referral_download&utm_term=en)
- **Shareable Guide Link:** [S05/S06/S10 Guide (S06 referral)](https://boss.lemonai.ai/guides/industry-templates-s05-s10/?utm_source=referral&utm_medium=referral&utm_campaign=202701_rsi_templates&utm_content=s06_referral_guide&utm_term=en)

```markdown
S06 Open-Source Community & Release Ops blueprint for LemonBoss v2.7.0 (macOS 13+, local-first BYO): 4 roles, mandatory release-notes gate, inspectable JSON snapshots.
Download: https://boss.lemonai.ai/download/?utm_source=referral&utm_medium=referral&utm_campaign=202701_rsi_templates&utm_content=s06_referral_download&utm_term=en
```

## How to Use

1. **Recommended (one-click in app):** Open LemonBoss v2.7.0 on macOS → **Explore** → select **Open-Source Community & Release Ops (S06)** → confirm the permission checklist and local workspace folder.
2. **Local inspection & diffing:**
   ```bash
   unzip -l oss-community-boss.lbtemplate
   unzip -l company-oss-community.lbtemplate
   ```
   Review `boss-template.pipeline.json`, `pipeline.json`, and `boss-template.company.json` directly in this folder to audit roles, queues, connectors, and approval gates. External unsigned `.lbtemplate` archives are blocked by LemonBoss v2.7.0's Ed25519 security policy (`UNSIGNED_PACKAGE`) and are provided here for transparent auditing and customization reference — use **Explore** (`bundled_official`) in the desktop app for instant one-click launch.
