# SAFE Coordinated Vulnerability Disclosure Policy

SAFE aims to coordinate remediation and disclosure in a way that protects users while recognizing responsible research.

## 1. Confidential handling

Researchers should submit findings privately and keep non-public vulnerability details confidential while SAFE investigates and coordinates remediation. SAFE will restrict access to reports to people who need them for triage, remediation, legal, or incident-response purposes, where practicable.

## 2. Proposed disclosure timeline

The following are coordination targets, not automatic publication deadlines:

| Milestone | Target |
|---|---:|
| Acknowledge report | 3 business days |
| Initial triage | 10 business days |
| Status update while open | At least every 30 calendar days |
| Remediation | Based on severity, complexity, and risk |
| Public disclosure | Coordinated after a fix or effective mitigation is available |

SAFE will discuss a reasonable disclosure date with the reporter. The parties should consider severity, active exploitation, user exposure, availability of mitigations, and release readiness.

## 3. Extensions and delays

If SAFE needs additional time, it will aim to explain the reason and provide a revised status. If a researcher needs an extension, they should request it before the agreed disclosure date and explain why.

A report involving active exploitation or immediate risk may require accelerated handling and disclosure decisions.

## 4. Public disclosure

A coordinated advisory may include:
- Advisory identifier (for example, `SAFE-SA-YYYY-NNNN`).
- Summary and affected product/component.
- Affected and fixed versions.
- Severity and CVSS vector, if assessed.
- CWE classification, if applicable.
- Impact and prerequisites.
- Mitigation and remediation instructions.
- CVE ID, if assigned.
- Researcher credit, only with consent.

SAFE will not publish a researcher's identity or contact information without permission, except where legally required.

## 5. Researcher disclosure

Researchers should not publish technical details, proof-of-concept code, screenshots, or customer-impact information before the agreed disclosure date. If coordination breaks down, contact SAFE and make reasonable efforts to avoid exposing users to unnecessary risk. Nothing in this policy is intended to restrict legally protected activity or rights that cannot lawfully be waived.

## 6. Duplicate reports

SAFE may treat reports describing the same underlying root cause as duplicates. Where possible, SAFE will explain the decision. Recognition, if any, is discretionary and subject to consent.

## 7. No guaranteed publication

Not every report will result in a public advisory. SAFE may decline publication for non-security issues, duplicates, false positives, out-of-scope findings, or issues that do not warrant a security notice.

## 8. Contact

`[SECURITY_CONTACT_EMAIL]`
