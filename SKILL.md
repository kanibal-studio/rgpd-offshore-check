---
name: rgpd-offshore-check
description: Generate a GDPR gap report from a JSON answers file for customer-service or call-centre processing outsourced outside the EU/EEA (e.g. Morocco, Tunisia, Madagascar). Checklist only — not legal advice and not a certification. Use when reviewing transfer safeguards, DPA clauses, security controls, or breach readiness before DPO or legal review. Do not treat an empty gap list as compliance.
license: MIT
compatibility: Requires Python 3.9+ (standard library only, no network access).
triggers:
  - "GDPR gap report for offshore customer service"
  - "RGPD checklist for call centre outside EU"
  - "check SCC and transfer impact assessment gaps"
---

# Offshore customer-service GDPR checklist (`rgpd-offshore-check`)

Compare a JSON answers file describing customer-service or call-centre processing outside the EU/EEA against a built-in GDPR checklist and output a structured gap report in Markdown or JSON.

**Not legal advice. Not a certification.** This prepares discussions with a Data Protection Officer (DPO) or legal counsel. Zero blocking gaps only means the *declared* answers show no blocking gap; the controller remains accountable under GDPR Art. 5(2) and Art. 24.

## When to use

Trigger this skill when the user asks to:
- Produce a GDPR/RGPD gap report for outsourced support or call-centre operations outside the EU/EEA.
- Check whether declared answers cover transfer instruments (SCCs, adequacy, TIA), DPA terms, security measures, and breach notification.
- Prepare a DPO or counsel review checklist from partial facts (leaving unknown items explicitly marked to verify).

## Procedure

1. Gather only the facts explicitly supplied by the user, using the format in `examples/answers.json` or `examples/answers_minimal.json`. Leave unanswered questions omitted/unknown; never assume compliance controls exist.
2. Run the helper against the JSON answers file:
   ```sh
   python rgpd_offshore_check.py examples/answers_minimal.json
   python rgpd_offshore_check.py path/to/answers.json --lang fr
   python rgpd_offshore_check.py path/to/answers.json --json
   ```
   (Or `rgpd-offshore-check ...` when installed via pip.)
   Exit codes: `0` no blocking gap, `1` at least one blocking gap, `2` invalid input.
3. Present every blocking gap, warning, and item to verify faithfully without softening findings or declaring the operation GDPR-compliant.
4. Remind the user that findings rest solely on declared answers and require DPO or legal review.

If the user already has the optional local read-only [`kanibal-tools-mcp`](https://github.com/kanibal-studio/kanibal-tools-mcp) server configured, its `gdpr_offshore_gap_report` tool runs the same checklist without file access. Do not install servers or call external APIs.
