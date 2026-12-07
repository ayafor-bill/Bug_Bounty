# Logic Bypass in Email Update Flow via Client-Side Response Tampering — CWE-287

**Status:** `Accepted Risk`
**Severity:** High (7.1)
**Date Found:** 2026-10-25
**Date Resolved/Closed:** 2026-11-25
**Program:** Redacted

---

## Summary

A logic flaw in an authenticated profile-update flow allowed OTP (one-time-passcode) verification to be bypassed by tampering with the verification response in-flight, permitting an account's registered email to be changed to an arbitrary address — including one already in use by another account — without ever supplying a valid code.

---

## Methodology

- **Recon approach:** Mapped the standard account-settings flow (email change) and identified a client-trusted verification step in the request/response cycle.
- **Testing methodology used:** OWASP Testing Guide — authentication/session testing category.
- **Tools:** Burp Suite (Proxy/Repeater, response interception).

---

## Technical Detail

1. Logged into a test account and initiated an email-change request from the account settings page.
2. Submitted a new, unused email address to trigger the OTP verification step.
3. Intercepted the OTP verification request with the proxy before it reached the server.
4. Entered an arbitrary (incorrect) code to produce a normal "failed verification" server response, and intercepted that response rather than letting it reach the client.
5. Modified the intercepted response in place — flipping the failure indicator and status code to the values the client expects on a successful verification — then forwarded it.
6. The client treated the forged response as a legitimate success and completed the email change, with no valid OTP ever having been entered.
7. Confirmed the bypass was repeatable and that the new email was not required to be unique platform-wide — it could be set to an address already tied to a different, existing account.

```
[Client-side trust decision keyed off a tamperable field in the OTP-verification response.
No server-side re-validation of verification state before committing the email change.
Exact field names, endpoints, and payload values withheld.]
```

---

## Impact

On its own, the OTP bypass only let an attacker modify their *own* account's email without a valid code — limited blast radius. The severity comes from a second, chained issue: the platform did not enforce email uniqueness across accounts, so the bypass could be used to assign a victim's existing email address to an attacker-controlled account. That changes the trust boundary from "self-harm only" to "affects a third party," which is the basis for the High rating.

Concrete downstream risks flagged in the report (not all independently exploited, due to scope/data-access restrictions):

- **Account/identity collision** — two accounts sharing one email with no ownership verification breaks any flow that treats email as a unique identifier.
- **Password reset / account recovery hijacking** — if reset flows route by email rather than strict account ID, this could provide a path to victim account takeover without touching the victim's inbox or credentials. Flagged as the highest-value follow-up but not fully exploited.
- **"Login with email" ambiguity** — unclear which account authenticates when two accounts share an email with different passwords.
- **Transactional notification leakage** — receipts, security alerts, or other account notifications could be misdirected depending on how the backend resolves "the account with email X."
- **Underlying data-integrity assumption broken** — email uniqueness is very likely relied on elsewhere in the application in ways that weren't tested.

---

## Outcome

- Closed as **Accepted Risk** — the vendor acknowledged this is a known, previously-reported bypass class. Their stated position: unverified accounts created/altered this way are not eligible for reward, and such accounts are purged automatically if not validated within 90 days, so they treat it as an accepted/known risk rather than remediating.

---

## What I'd Do Differently / Lessons Learned

Next time:
- Test the uniqueness/collision angle (second account sharing the victim's email) *before* reporting, since that's what separates a low-impact self-bypass from a real cross-account issue.
- When a report lands on a client-trust logic flaw, explicitly test and document the downstream flows (password reset, login-by-email) rather than listing them as untested hypotheticals — triagers weigh demonstrated impact far more heavily than described impact.

Lesson Learned:
- A technically valid bypass with impact confined to the reporter's own account is routinely treated as a known/accepted risk. Business impact — not proof that a flaw exists — is what drives severity and reward decisions.

---

## Disclosure Note

*Target identity redacted per responsible disclosure norms. Vulnerability class and methodology shared for educational purposes. No real user data was accessed or exposed in the course of this research.*
