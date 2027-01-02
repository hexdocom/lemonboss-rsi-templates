# 10-Minute macOS Seed Quickstart (v2.9.0)

This public quickstart helps independent developers and small-team founders on **macOS 13+** verify, install, and launch one bundled AI company template from LemonBoss **`v2.9.0`** (`v2.9.0-lemonboss.20270101`) using their own model API key (BYO, free forever locally).

- **Supported platforms:** macOS 13+ desktop only (Apple Silicon `arm64` and Intel `x64`, Apple-notarized DMGs).
- **Not shipped:** Windows, iOS, Android, and hosted cloud execution are not available.
- **License boundary:** This repository (`hexdocom/lemonboss-rsi-templates`) is an **MIT starter repo** for docs and inspectable starter snapshots; upstream `.lbtemplate` manifests ship under `lemonboss-free-v1`.
- **No account / no server required:** Run Day-1 workflows in local `artifact_only` mode with external connectors off by default.

---

## Step 1 — Download and verify SHA-256 checksum (2 min)

Get the notarized installer directly from the [public `v2.9.0` GitHub Release](https://github.com/hexdocom/lemonboss-releases/releases/tag/v2.9.0-lemonboss.20270101) (English) or the [official download page](https://boss.lemonai.ai/download/?utm_source=github&utm_medium=community&utm_campaign=202701_rsi_templates&utm_content=seed_qs_download&utm_term=en) (defaults to Chinese static HTML; switch to EN in-page).

Verify the downloaded DMG matches the published release digest before opening:

```bash
# Apple Silicon (arm64)
shasum -a 256 ~/Downloads/lemonboss-macos-arm64.dmg
# Expected: de104b5fa209cdf5efb44b721184cf091bd87cc40fc9d19569af1457941b7cee

# Intel (x64)
shasum -a 256 ~/Downloads/lemonboss-macos-x64.dmg
# Expected: 3da1e673e77d6b114c253da44589d7b101f6e411eb7fac2f9c633c89780dc0f7
```

Mount the DMG, drag **LemonBoss** into `/Applications`, and eject the volume.

---

## Step 2 — Inspect a template read-only before launching (2 min)

Preview the browser-side org blueprint first with zero uploads in the [Org Blueprint Generator](https://boss.lemonai.ai/tools/org-blueprint-generator/?utm_source=github&utm_medium=community&utm_campaign=202701_rsi_templates&utm_content=seed_qs_tool&utm_term=en), or clone this MIT starter repo to inspect the real archives and JSON snapshots on disk:

```bash
git clone https://github.com/hexdocom/lemonboss-rsi-templates.git
cd lemonboss-rsi-templates
unzip -l templates/s06-open-source-community-release-ops/oss-community-boss.lbtemplate
unzip -l templates/s06-open-source-community-release-ops/company-oss-community.lbtemplate
```

Read `boss-template.pipeline.json`, `pipeline.json`, and `boss-template.company.json` directly on GitHub to check every role, queue, daily budget default, and mandatory human approval gate before running anything.

> **Security policy note (`UNSIGNED_PACKAGE`):** External `.lbtemplate` archives loaded via `local_cache` require a trusted Ed25519 `signature.sig`. The unsigned `.lbtemplate` files here are `v2.7.0` reference exports for transparent auditing and diffing. Launch from **Explore** inside LemonBoss (`bundled_official`) for instant verified setup without manual key configuration.

---

## Step 3 — Launch one bundled template in `artifact_only` mode (4 min)

1. Open **LemonBoss** (`v2.9.0`) and add your own model API key (BYO). No LemonAI server or paid credit pack is required for local desktop execution.
2. Open **Explore** and pick one of the three templates showcased in this repo (`bundled_official` in `v2.7.0`–`v2.9.0`):
   - **S06 — Open-Source Community & Release Ops** (`$15/day` default cap · 4 roles · gate: `release-notes-gate`)
   - **S07 — Recruiting Studio** (`$18/day` default cap · 6 roles · gates: `outreach-approval`, `interview-coordination`)
   - **S10 — Design & Dev Agency Ops** (`$20/day` default cap · 5 roles · gates: `estimate-proposal`, `acceptance-and-billing`)
3. Review the permission summary (automated local drafts vs actions that always pause for owner approval).
4. Choose a clean local workspace folder and keep external connectors turned **off** for your first run.
5. Trigger one Day-1 task and verify Markdown output appears inside your chosen workspace folder while approval-gated actions remain paused.

---

## Step 4 — Optional zero-PII feedback checklist (2 min)

If you want to report setup friction or confirm a clean launch, open a GitHub issue on this repository or email `feedback@lemonai.cc`. Include only non-personal environment fields:

- Mac chip & macOS version (e.g., `arm64 / macOS 15.x` or `x64 / macOS 14.x`)
- Release tag verified (`v2.9.0-lemonboss.20270101`) and checksum match (`PASS` / `FAIL`)
- Template launched (`S06`, `S07`, or `S10`) and mode (`Explore bundled_official` / `artifact_only`)
- First blocker step (`Step 1` / `Step 2` / `Step 3`) and sanitized error code if any

**Do not paste** API keys, tokens, personal file paths containing your username, emails, or client data.

---

## Helpful Links

- [Product Overview (EN)](https://boss.lemonai.ai/en/?utm_source=github&utm_medium=community&utm_campaign=202701_rsi_templates&utm_content=seed_qs_enhome&utm_term=en)
- [Free Browser Tool: Org Blueprint Generator](https://boss.lemonai.ai/tools/org-blueprint-generator/?utm_source=github&utm_medium=community&utm_campaign=202701_rsi_templates&utm_content=seed_qs_tool&utm_term=en)
- [Public Release v2.9.0-lemonboss.20270101](https://github.com/hexdocom/lemonboss-releases/releases/tag/v2.9.0-lemonboss.20270101)
- [Official Download Page (ZH default, switch to EN in-page)](https://boss.lemonai.ai/download/?utm_source=github&utm_medium=community&utm_campaign=202701_rsi_templates&utm_content=seed_qs_download&utm_term=en)
- [Back to MIT starter repo README](../README.md)
