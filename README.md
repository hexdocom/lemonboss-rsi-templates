# LemonBoss RSI AI Company Templates

Official public **MIT starter repo** of **`.lbtemplate`** packages and inspectable JSON snapshots for **LemonBoss** (current shipped desktop release: **`v2.9.0`**; `.lbtemplate` reference exports below are from `v2.7.0`, and `S06`/`S07`/`S10` ship as `bundled_official` in `v2.7.0`–`v2.9.0`) — local-first, BYO-model (free forever) AI company templates built for **macOS 13+ desktop** (Apple Silicon `arm64` and Intel `x64`, Apple-notarized installers).

> **Platform & privacy note:** LemonBoss is a **macOS 13+ desktop application** (Apple Silicon & Intel). It runs local-first with your own models (BYO) and keeps deliverables in your chosen local workspace folder. No external hosting, recruiting, or finance account is required to run Day-1 workflows.

[Try Org Blueprint Generator (Browser, No Install)](https://boss.lemonai.ai/tools/org-blueprint-generator/?utm_source=github&utm_medium=community&utm_campaign=202701_rsi_templates&utm_content=root_blueprint_tool&utm_term=en) · [Download LemonBoss for macOS](https://boss.lemonai.ai/download/?utm_source=github&utm_medium=community&utm_campaign=202701_rsi_templates&utm_content=root_hero_download&utm_term=en) · [Product Overview (EN)](https://boss.lemonai.ai/en/?utm_source=github&utm_medium=community&utm_campaign=202701_rsi_templates&utm_content=root_en_overview&utm_term=en) · [RSI Company Quickstart](https://boss.lemonai.ai/guides/rsi-company-quickstart/?utm_source=github&utm_medium=community&utm_campaign=202701_rsi_templates&utm_content=root_rsi_quickstart&utm_term=en)

---

## 3-Minute Walkthrough (No Install Required to Start)

Want to see how a local-first AI company blueprint works before downloading the macOS app?

1. **Minute 1 — Draft in your browser (zero uploads):** Open the free [Org Blueprint Generator](https://boss.lemonai.ai/tools/org-blueprint-generator/?utm_source=github&utm_medium=community&utm_campaign=202701_rsi_templates&utm_content=walkthrough_min1_tool&utm_term=en), pick a starter scenario (`S06`–`S10` or Indie), set a daily BYO budget cap, and export `SOUL.md`, `TARGET.md`, `blueprint.json`, and an SVG org chart locally in your browser.
2. **Minute 2 — Audit a real blueprint on disk:** Inspect any scenario's role graph, queues, and approval gates right here on GitHub (JSON snapshots) or read-only via `unzip -l`:
   ```bash
   git clone https://github.com/hexdocom/lemonboss-rsi-templates.git
   cd lemonboss-rsi-templates
   unzip -l templates/s06-open-source-community-release-ops/oss-community-boss.lbtemplate
   unzip -l templates/s06-open-source-community-release-ops/company-oss-community.lbtemplate
   ```
3. **Minute 3 — Launch in `artifact_only` mode on macOS 13+:** Install LemonBoss **`v2.9.0`** ([download page](https://boss.lemonai.ai/download/?utm_source=github&utm_medium=community&utm_campaign=202701_rsi_templates&utm_content=walkthrough_min3_download&utm_term=en) · [public release notes](https://github.com/hexdocom/lemonboss-releases/releases/tag/v2.9.0-lemonboss.20270101)), open **Explore**, choose **S06**, **S07**, or **S10**, pick a local workspace folder, and start generating Day-1 Markdown drafts with external connectors turned off.

---

## Included Templates (v2.7.0 Reference Exports · Compatible with v2.7.0–v2.9.0)

Each scenario ships **two real `.lbtemplate` archives** (standard ZIP archives using `boss-template.json` + `pipeline.json`) **plus** readable JSON snapshots (`boss-template.pipeline.json`, `pipeline.json`, and `boss-template.company.json`) so you can audit every role, queue, connector, and approval gate directly on GitHub:

- **Pipeline `.lbtemplate` (`schemaVersion: 1`)** — Standalone execution workflow (`artifact_only` delivery mode, zero required connectors; includes all role `SKILL.md` files, docs, and Day-1 checklists inside the archive).
- **Company `.lbtemplate` (`schemaVersion: 2`, `kind: "company"`)** — Five-layer RSI company blueprint pairing an **AI Chief of Staff** and **Business Review Coach** with the scenario pipeline under strict read-only trace isolation (includes governance contracts, eval seeds, SOP, and Day-1 drafts inside the archive).

| Scenario | Template Directory | Pipeline ID & Roles | Stages & Mandatory Gates | Daily Budget Default |
| --- | --- | --- | --- | --- |
| **S06** | [Open-Source Community & Release Ops (`开源社区与发版运营`)](./templates/s06-open-source-community-release-ops/) | `official/oss-community-boss` (4 roles) | 4 stages · 1 mandatory gate (`release-notes-gate`) | `$15/day` |
| **S07** | [Recruiting Studio (`猎头工作室`)](./templates/s07-recruiting-studio/) | `official/recruiting-boss` (6 roles) | 6 stages · 2 mandatory gates (`outreach-approval`, `interview-coordination`) | `$18/day` |
| **S10** | [Design & Dev Agency Ops (`设计开发外包工作室`)](./templates/s10-design-dev-agency-ops/) | `official/agency-ops-boss` (5 roles) | 5 stages · 2 mandatory gates (`estimate-proposal`, `acceptance-and-billing`) | `$20/day` |

---

## How to Use These Templates in LemonBoss (v2.7.0–v2.9.0)

### Option 1 — Instant launch inside LemonBoss (bundled official catalog)

S06, S07, and S10 ship inside the official LemonBoss `v2.7.0–v2.9.0` desktop catalog (`bundled_official`):

1. Install **LemonBoss v2.9.0** for macOS from the [download page](https://boss.lemonai.ai/download/?utm_source=github&utm_medium=community&utm_campaign=202701_rsi_templates&utm_content=root_hero_download&utm_term=en).
2. Open **Explore** in the desktop app.
3. Choose **Open-Source Community & Release Ops (S06)**, **Recruiting Studio (S07)**, or **Design & Dev Agency Ops (S10)** (either the standalone workflow or the full RSI company blueprint).
4. Review the permission checklist (automated actions vs actions that always wait for your approval) and pick a local workspace folder.
5. Start in **local artifact mode** — optional connectors stay off until you explicitly enable them.

### Option 2 — Read-only archive inspection & diffing

Each `.lbtemplate` file is a standard ZIP archive matching the readable JSON snapshots (`boss-template.pipeline.json`, `pipeline.json`, and `boss-template.company.json`) in the same folder. Inspect an archive's contents without installing it:

```bash
unzip -l templates/s06-open-source-community-release-ops/oss-community-boss.lbtemplate
unzip -l templates/s06-open-source-community-release-ops/company-oss-community.lbtemplate
```

You can also open `boss-template.pipeline.json`, `pipeline.json`, and `boss-template.company.json` directly on GitHub or in any editor to audit roles, queues, connectors, and approval gates.

> **Signature verification notice (v2.7.0–v2.9.0 security policy):** External `.lbtemplate` files loaded from `local_cache` require a valid Ed25519 `signature.sig` verified against a trusted keyring; unsigned external packages are blocked by LemonBoss (`UNSIGNED_PACKAGE`). Unsigned archives in this repository were exported from `v2.7.0` and are provided for transparent auditing, diffing, and customization reference. Use **Option 1 (Explore)** (`bundled_official`) for immediate one-click launch without manual key setup.

---

## Safety & Privacy Guardrails

- **Local artifact mode first (`deliveryContract: "artifact_only"`):** Every template produces local Markdown drafts and checklists inside `{{workspacePath}}` with `requiresExternalCredentials: false`.
- **Mandatory human approval gates:** Releases, public statements, candidate outreach, compensation notes, candidate-data retention decisions, quotes, and billing reminders always pause for explicit owner sign-off.
- **No hardcoded secrets or absolute paths:** All templates use `{{workspacePath}}`, `{{bossDir}}`, and `{{companyName}}` placeholders and carry empty `network: []` scopes by default.
- **Bilingual Day-1 artifacts:** Starter Day-1 checklists and sample draft packs follow the upstream `v2.7.0` export format and include Chinese headings alongside English labels where shipped.

---

## Attribution & One-Click Share (No Invite Codes)

LemonBoss desktop (local-first BYO) is **free forever** with no account-credit or invite-code system. Every official template carries clear author attribution and a clean share link carrying Canonical UTM (`utm_source=referral&utm_medium=referral`) so community maintainers can measure which blueprints actually help founders get started:

- **Author / Maintainer:** LemonBoss Team (`hexdocom`) — community PR contributors are credited by `@github-handle` directly in the template table and folder README.
- **License:** Repository docs & starter kit under [MIT License](./LICENSE) (MIT starter repo); upstream `.lbtemplate` manifests ship under `lemonboss-free-v1`.
- **Shareable Browser Tool Link (Referral UTM):** `https://boss.lemonai.ai/tools/org-blueprint-generator/?utm_source=referral&utm_medium=referral&utm_campaign=202701_rsi_templates&utm_content=root_referral_tool&utm_term=en`
- **Shareable Download Link (Referral UTM):** `https://boss.lemonai.ai/download/?utm_source=referral&utm_medium=referral&utm_campaign=202701_rsi_templates&utm_content=root_referral_download&utm_term=en`
- **Shareable English Overview Link (Referral UTM):** `https://boss.lemonai.ai/en/?utm_source=referral&utm_medium=referral&utm_campaign=202701_rsi_templates&utm_content=root_referral_enhome&utm_term=en`

Copy-paste Markdown snippet for docs, newsletters, or awesome-lists:

```markdown
- [LemonBoss RSI AI Company Templates (S06/S07/S10)](https://github.com/hexdocom/lemonboss-rsi-templates) — MIT starter repo with `.lbtemplate` blueprints & JSON snapshots for local-first BYO AI teams on macOS 13+ ([browser tool](https://boss.lemonai.ai/tools/org-blueprint-generator/?utm_source=referral&utm_medium=referral&utm_campaign=202701_rsi_templates&utm_content=root_referral_tool&utm_term=en) · [download](https://boss.lemonai.ai/download/?utm_source=referral&utm_medium=referral&utm_campaign=202701_rsi_templates&utm_content=root_referral_download&utm_term=en) · [overview](https://boss.lemonai.ai/en/?utm_source=referral&utm_medium=referral&utm_campaign=202701_rsi_templates&utm_content=root_referral_enhome&utm_term=en))
```

---

## Guides & References

- [Free Browser Tool: Org Blueprint Generator](https://boss.lemonai.ai/tools/org-blueprint-generator/?utm_source=github&utm_medium=community&utm_campaign=202701_rsi_templates&utm_content=root_guides_tool&utm_term=en)
- [LemonBoss v2.9.0 Public Release Notes (macOS)](https://github.com/hexdocom/lemonboss-releases/releases/tag/v2.9.0-lemonboss.20270101)
- [10-Minute macOS Seed Quickstart (v2.9.0)](./docs/macos-seed-quickstart.md)
- [Industry Templates Guide (S05 / S06 / S10)](https://boss.lemonai.ai/guides/industry-templates-s05-s10/?utm_source=github&utm_medium=community&utm_campaign=202701_rsi_templates&utm_content=root_guide_s05_s10&utm_term=en)
- [Industry Templates Guide (S07 / S08 / S09)](https://boss.lemonai.ai/guides/industry-templates-s07-s09/?utm_source=github&utm_medium=community&utm_campaign=202701_rsi_templates&utm_content=root_guide_s07_s09&utm_term=en)
- [Contributing sanitized templates](./CONTRIBUTING.md)
- [MIT License](./LICENSE)
- Questions or feedback: `feedback@lemonai.cc`
