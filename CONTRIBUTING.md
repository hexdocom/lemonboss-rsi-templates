# Contributing to LemonBoss RSI Templates

Thank you for contributing open, sanitized templates for **LemonBoss v2.7.0** on macOS 13+ desktop.

## What belongs in this repository

- Self-contained `.lbtemplate` archives (ZIP format containing `boss-template.json` and, for workflow templates, `pipeline.json`)
- Readable JSON snapshots (`boss-template.pipeline.json`, `pipeline.json`, `boss-template.company.json`) for transparent review on GitHub
- Plain-language documentation covering roles, stages, approval gates, and optional connectors

## Package requirements

1. **Manifest schema:** Include a valid `boss-template.json` targeting `"engine": ">=2.0.0 <3.0.0"`.
2. **Local-first defaults:** Prefer `"deliveryContract": "artifact_only"` with `"network": []` and `"required": false` on all connectors so new users can start safely without external credentials.
3. **Approval gates:** Keep irreversible external actions (`release.publish`, `outreach.send`, `compensation.communicate`, `candidate_data.retain`, `pricing_or_policy.change`, `publish.external`, `billing.refund`, `budget.override`) inside `permissions.approvalRequired` and mark high-risk pipeline stages with `"approvalGate": "mandatory"`.
4. **Placeholder hygiene:** Use `{{workspacePath}}`, `{{bossDir}}`, `{{timezone}}`, and `{{dailyBudgetUsd}}` instead of hardcoded machine paths.
5. **No secrets or personal data:** Never commit API keys, tokens, private keys, cookies, webhook URLs, local filesystem paths, internal IP addresses, customer records, or non-official email addresses.
6. **Accurate platform copy:** LemonBoss currently targets **macOS 13+ desktop** (Apple Silicon `arm64` and Intel `x64`). Do not claim unshipped operating systems or fabricated efficiency numbers.

## Author Attribution & Share Links

There is no invite-code or credit-referral program in LemonBoss — desktop local BYO is free forever. Contributors are credited directly with their author block instead:

```markdown
- **Author:** @your-github-handle
- **License:** MIT / lemonboss-free-v1
- **Share & Launch Link:** `https://boss.lemonai.ai/download/?utm_source=referral&utm_medium=referral&utm_campaign=202701_rsi_templates&utm_content=<slug>_referral_download&utm_term=en`
```

Please stick to lowercase `[a-z0-9_]` UTM values, keep `utm_source=referral&utm_medium=referral`, avoid `sk*`/`pk*` prefixes in `utm_content`, and never embed personal emails or tracking identifiers.

## Submitting a change

1. Fork this repository and add your template under `templates/<scenario-slug>/`.
2. Include a concise English `README.md` listing role count, pipeline stages, mandatory approval gates, default daily budget, and step-by-step usage instructions.
3. Verify your JSON files parse cleanly, your `.lbtemplate` archive matches the snapshots, and zero secrets or personal data appear in any file.
4. Open a pull request describing the workflow problem solved and which actions require human approval.

For questions, reach the maintainers at `feedback@lemonai.cc`.
