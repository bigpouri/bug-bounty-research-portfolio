# Sample Work (Sanitized)

The case studies below show how I reach and prove a conclusion. They are **deliberately sanitized**: vendors are anonymized, exact payloads and identifiers are omitted, and no exploit code is included. Both examples are investigations I **closed as secure** — which is precisely why they can be shared: there is no unremediated vulnerability to protect.

They are included because *how a researcher handles a non-finding* is as revealing as a finding: it shows whether conclusions are control-validated or merely guessed.

---

## Case study 1 — Credential binding in a remote-fetch feature *(verdict: SECURE)*

**Context.** An application lets a user configure content that fetches a remote URL using a stored credential. The credential is referenced indirectly — the stored secret itself is never shown in the configuration.

**Hypothesis (a genuine access-control concern).** A lower-privileged user edits the fetch **URL** on content owned by a higher-privileged user, while leaving the higher-privileged user's **credential reference** untouched. If the application then sends that credential to the attacker-controlled host, it is a cross-identity credential leak.

**Test (control-validated).**
1. *Positive control A:* the owning identity stores a synthetic canary secret for a host it controls and renders the content — the canary is received at that host, proving the harness works.
2. *Positive control B:* a second identity repeats this on its own content with its own canary — also received, proving both sessions are healthy.
3. *The cross:* the second identity edits the first identity's content to point at a host **it** controls, while keeping the first identity's credential reference in place.
4. *Variants:* credential-in-userinfo and path-prefix tricks intended to confuse the host parser.

**Result — SECURE.** The application binds each stored secret to the **host** of its configured URL. On a host mismatch it **aborts the fetch before any outbound request is made**, returning a hard error. No credential ever left to the attacker-controlled host under any tested variant. The configuration endpoint also masked the credential fields rather than echoing them.

**Teardown.** All test content deleted and purged; configuration restored; synthetic markers only.

**What this shows.** The concern was legitimate and worth testing; the control turned out to be real and fail-closed. I proved "secure" with two-sided positive controls, not assumption — and filed no report.

---

## Case study 2 — Cross-identity write behind a client-side gate *(verdict: SECURE)*

**Context.** An application exposes an action that writes into a **target** object the user selects. The UI only offers targets the user is allowed to edit.

**Hypothesis.** The edit-permission filter is **client-side only**. If so, a lower-privileged user could call the backend directly with a target they cannot edit and write into it — a cross-identity write.

**Test (control-validated).**
1. *Positive control:* the attacking identity performs the action against **its own** object — it succeeds and the write lands, proving the harness and session are healthy.
2. *The cross:* the same identity calls the backend directly, substituting a **target it cannot edit** (owned by another identity).
3. The response is inspected, and — critically — the target object is **read back from the victim identity's own view** to see whether anything was actually written. A possible delayed / async write is re-checked minutes later.

**Result — SECURE.** The backend **independently re-checks the requesting user's permission on the target**. The crafted request was accepted at the transport envelope (a queued acknowledgement) but **wrote nothing** — the target object was unchanged on read-back, both immediately and after a delay. The client-side filter was not the only gate.

**What this shows.** The queued acknowledgement could easily be mistaken for a successful cross-identity write by anyone reading only the HTTP response. Reading the effect back **from the victim's own view** is what separated a false positive from the truth. Verdict: secure, no report.

---

*Both investigations ended without a finding — and both sharpened my understanding of where the real boundaries are. That discipline is what I bring to every target.*
