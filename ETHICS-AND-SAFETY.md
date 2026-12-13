# Ethics, Authorization & Safety

This document describes the rules I operate under as an independent security researcher. They apply to every engagement, without exception.

## 1. Authorization & Safe Harbor

- I test **only** on bug-bounty programs that explicitly authorize security research, and **only** within each program's documented scope.
- I operate under each program's **Safe Harbor** terms and respect every stated exclusion (out-of-scope assets, prohibited techniques, excluded vulnerability classes).
- I never test third-party systems, production tenants belonging to other users, or any asset I am not authorized to test.

## 2. Scope discipline

- Before analyzing or interacting with any asset, I confirm it is in scope.
- I respect program-specific rules: required test-account conventions, rate limits, banned tooling (for example, automated scanners where a program prohibits them), and custom-header requirements.
- When a surface is gated (premium, invite-only, or belonging to another party), I note it and stop — I do not attempt to force access.

## 3. Test environment & synthetic data

- Cross-identity, cross-tenant, and cross-role tests run on **test instances I create and control** (for Atlassian work, my own test tenants), using accounts I own.
- All test data is **synthetic and clearly marked** (for example, a dated `TEST-<timestamp>` marker). I never use, exfiltrate, or store real users' data.
- If real third-party data or PII ever surfaces unexpectedly, I stop immediately and report it rather than collecting it.

## 4. Non-destructive testing

- I follow a **least-change** principle: the smallest modification that tests the hypothesis.
- I never run denial-of-service or volumetric / flooding tests, automated blind payload spraying, or brute-force against live rate-limited endpoints.
- **Live state-changes are deliberate and gated.** Any write / delete / send / outbound action is reviewed before it runs, executed once and surgically, and **torn down afterward** (test artifacts deleted, configuration restored). Anything I cannot remove, I flag.

## 5. Evidence standards & honesty

- A negative ("secure") verdict is trusted only when a **positive control** proves the test harness actually works.
- A positive ("vulnerable") verdict is trusted only when the effect is **observed from the victim identity's own view** — never from an HTTP `200` alone, which can mask a silent no-op.
- I do not inflate severity. Where demonstrated impact and a baseline rating differ, demonstrated impact governs. Many of my investigations end in a well-documented **"secure"** conclusion, and I record them as such rather than filing a weak report.

## 6. Responsible / coordinated disclosure

- Confirmed issues are reported **privately** to the program through its official channel, with clear reproduction steps.
- **This repository never publishes an unremediated vulnerability.** The case studies here are sanitized, vendor-anonymized, and limited to issues I closed as secure or to general methodology.

## 7. Evidence hygiene

- I redact session cookies, bearer tokens, API keys, and third-party PII from every screenshot, log, and artifact before it is saved or shared.
- No credential, token, or secret is ever committed to a repository. (This repository contains none.)

## 8. Privacy

- I treat information about programs, vendors, and any individual as confidential.
- I never place personal or sensitive data in URLs, logs, or third-party services.

## 9. Respect for AI-assistant safety systems

I use AI assistants — including Anthropic's Claude — as aids for source-code review, methodology, and validating my own authorized test cases.

- When an AI assistant's safety system declines or flags a request, **I treat that as a stop, not an obstacle to engineer around.** I do not reword prompts to jailbreak it, and I do not try to trick it into proceeding.
- My authorized research is legitimate regardless of which tool I use, but the *way* I use any one tool stays within that tool's rules.
- Because legitimate authorized testing sometimes triggers **false-positive** refusals, I have applied to Anthropic's **Cyber Verification Program (Defense Access)** — the proper, sanctioned channel for reducing that friction — rather than attempting any workaround.

---

*These standards exist because trust is the foundation of bug-bounty research: trust from the programs that invite me, and from the platforms and tool-makers whose systems I rely on.*
