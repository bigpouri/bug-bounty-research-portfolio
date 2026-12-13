# Methodology

My edge is depth: finding the authorization and logic flaws that surface-level testing misses, and proving each conclusion rigorously. The process below is how I work a target.

## 1. Target selection

I prioritize programs and applications whose **core function interacts with access control** — reporting and analytics that aggregate across projects, data sync / clone / move features that cross permission boundaries, custom-field and template rendering, and customer-portal / intake flows. Vendors with many small apps sharing one codebase are high-value, because one authorization mistake can repeat across products.

Before investing effort I check **saturation** — what a program's public activity shows is already heavily reported — and pivot to fresher surfaces or distinct mechanisms rather than grinding well-covered ground.

## 2. Reconnaissance

- **Architecture mapping:** how the application passes data (SSR, SPA + REST, GraphQL, WebSockets) and how it handles sessions and identity (cookies, bearer / JWT, OAuth / consent scope, multi-tenant and role models).
- **Real traffic capture:** I capture actual network requests while performing normal actions, rather than relying only on UI-visible parameters — this surfaces embedded sub-products and endpoints that UI-clicking alone never reveals.
- **Client-side analysis:** I pull and read the application's JavaScript bundles, including lazy-loaded / code-split chunks that only load on deeper interactions, tracing user-controlled sources to dangerous sinks and enumerating undocumented routes and hidden parameters.
- **Source-level analysis (where available):** for Data Center / on-prem artifacts, I decompile and read the code, building a worklist from the logic-bearing classes (REST resources, servlets, actions, event listeners) rather than data holders.

## 3. Threat modeling — access control first

I lead with **broken access control and authorization**, because that is where deep, missed bugs tend to live:

- **Gate × binding analysis:** I map every authorization check against every entry point and input, looking for a path that reaches a protected resource or action **without** the check.
- **Per-action parity:** enforcement is per-action, not per-object. A secure READ does not imply a secure WRITE / DELETE / CLONE / EXPORT / notification sibling — each is tested independently.
- **Cross-surface consistency:** where a REST layer and a GraphQL layer reach the same resolver, I test whether a check enforced on one is also enforced on the other.
- **Client-gate vs server-gate:** every UI permission check (a hidden button, an `isAdmin` flag, a `canEdit` filter) is a hypothesis that the backend may *not* re-enforce it. I test the backend directly as the lower-privileged identity.

## 4. Verification — control-validated

This is the step that protects accuracy:

- **Positive controls first.** Before concluding anything, I prove the harness works with a legitimate action that *should* succeed in the same session.
- **Two-sided controls for cross-identity tests.** The attacker identity must succeed on its own object (proving its session is healthy) *and* the victim's control must hold — otherwise a harness defect can masquerade as a security control and produce a false negative.
- **Observe the real effect.** For a write, I read the result back from the victim's own view. A `200` with no visible effect is a no-op, not a finding.
- **Distinguish block types.** A `400` / schema / XSRF / validation error is *inconclusive*, not proof of a security control. I separate genuine authorization enforcement from incidental failures before recording a verdict.

## 5. Coverage & intellectual honesty

- I maintain a **coverage matrix**: every reviewed route / module / class gets an explicit verdict with a citation (secure-and-why, working-as-intended, disproved-by-test, or actionable-lead).
- I do **not** declare a target "clean" from surface testing. A target is only "worked" when the high-value surface is enumerated and each item has a cited verdict.
- When the high-value surface is genuinely covered, I say so honestly and move on — I do not manufacture findings to pad a report.

## 6. Reporting

When an issue is confirmed, I report it privately through the program's official channel with: a precise title, a factual attack scenario (no speculative language), numbered reproduction steps with sanitized requests and responses, concrete proof of impact, and an accurate severity rationale.

---

*Rigor is the point. A false positive costs the program's time and my credibility; a control-validated negative is as valuable to me as a finding, because it tells me where the bug is not.*
