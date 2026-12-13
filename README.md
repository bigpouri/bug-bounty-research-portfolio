# Application Security & Bug Bounty Research Portfolio

**Researcher:** `bigpouri` — independent application security researcher

---

## About this portfolio

I am an independent security researcher who hunts for vulnerabilities on **authorized bug-bounty programs** that operate under **Safe Harbor**. My focus is **broken access control (BAC), authorization, and identity / tenant-isolation flaws** in modern SaaS platforms and **Atlassian Marketplace** applications (Jira / Confluence apps, both Cloud and Data Center).

This repository documents **how I work** — my methodology, my evidence standards, and the ethical and operational discipline I hold myself to. It is intentionally a *curated portfolio*, not a raw data dump: vendor-specific identifiers and the details of any not-yet-remediated issue are redacted in line with **coordinated-disclosure** norms. See **[ETHICS-AND-SAFETY.md](ETHICS-AND-SAFETY.md)**.

## Why this repository is public

I use AI assistants — including Anthropic's Claude — as research aids for source-code review, methodology, and validation of my **own authorized** test cases. Legitimate, authorized security testing (for example, validating whether a candidate vulnerability is actually exploitable on a test instance I control) can occasionally trigger false-positive safety refusals.

This portfolio is **independently verifiable evidence** that my research is authorized, scoped, non-destructive, and ethical. It supports my application to Anthropic's **Cyber Verification Program (Defense Access)**, which exists to reduce exactly those false positives for verified defenders and researchers.

## What's here

| File | Contents |
|------|----------|
| **[METHODOLOGY.md](METHODOLOGY.md)** | How I approach a target: recon, threat modeling, access-control-first analysis, and control-validated verification. |
| **[ETHICS-AND-SAFETY.md](ETHICS-AND-SAFETY.md)** | Authorization, Safe Harbor, scope discipline, synthetic test data, non-destructive testing, responsible disclosure, evidence hygiene, and my respect for AI-assistant safety guardrails. |
| **[SAMPLE-WORK.md](SAMPLE-WORK.md)** | Sanitized case studies showing how I reach a conclusion — including investigations I *closed as secure* after rigorous testing. |

## Principles at a glance

- **Authorized targets only.** I test only in-scope assets on programs that invite research, under Safe Harbor.
- **My own test tenants, synthetic data.** Cross-identity tests run on test instances I control, using clearly-marked synthetic markers — never real users' data.
- **Non-destructive, with teardown.** I make the smallest possible change, and restore state afterward.
- **Control-validated conclusions.** A "secure" verdict is proven with positive controls; a "vulnerable" verdict is proven from the victim's own view, not from an HTTP status code.
- **Responsible disclosure.** Issues go to the program privately through its official channel; this repository never publishes an unremediated vulnerability.
- **Respect for AI safety systems.** I do not attempt to jailbreak or circumvent the safeguards of the AI tools I use.

---

*This repository contains no credentials, no third-party data, and no exploit code. It is a professional portfolio maintained for transparency and verification purposes.*
