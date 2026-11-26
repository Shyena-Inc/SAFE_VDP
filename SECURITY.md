# Security at SAFE

SAFE takes reports of security vulnerabilities seriously.

## Report privately

**Email:** `[SECURITY_CONTACT_EMAIL]`  
**Subject:** `[SAFE Security Report] <short title>`  
**PGP key:** `[OPTIONAL_PUBLIC_PGP_KEY_URL_OR_FINGERPRINT]`  
**Expected acknowledgment:** within 3 business days (target).

Please do not report undisclosed vulnerabilities through public GitHub issues, discussions, social media, or public pull requests.

## What to include

- A concise title and summary.
- Exact affected SAFE asset, endpoint, component, and version/build if known.
- Preconditions and account role required.
- Reproduction steps and a minimal proof of concept.
- Demonstrated impact and realistic attack scenario.
- Supporting screenshots, sanitized logs, or request/response samples.
- Your suggested severity and CVSS vector, if known.
- Your contact details and whether you consent to public acknowledgment.

Do not send passwords, access tokens, private keys, customer records, or unnecessary personal data. Redact secrets and personal information before sending evidence.

## What happens next

1. SAFE acknowledges receipt.
2. SAFE triages and attempts to reproduce the issue.
3. SAFE may ask for clarification or additional evidence.
4. SAFE assesses severity, affected versions, and remediation.
5. SAFE coordinates disclosure with the reporter.
6. SAFE may publish a security advisory and, where appropriate, coordinate a CVE.

See `VULNERABILITY_DISCLOSURE_POLICY.md`, `SCOPE.md`, and `DISCLOSURE_POLICY.md`.

## Scope and authorization

Only assets explicitly listed in `SCOPE.md` are authorized for testing, and only within the stated restrictions. The private SAFE source repositories, production data, employee accounts, internal infrastructure, and third-party services are excluded unless explicitly authorized in writing.

## No public vulnerability reports

If you believe you have found a vulnerability in SAFE, contact us privately. If you accidentally create a public issue containing sensitive details, do not add further details; notify SAFE immediately so it can be handled.

## Policy owner

`[LEGAL_ENTITY_OR_PROJECT_OWNER]`  
Last reviewed: `[YYYY-MM-DD]`
