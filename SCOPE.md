# SAFE Vulnerability Disclosure Program — Scope

**This file must be completed and verified before the VDP is announced.** An empty or placeholder scope does not authorize testing.

## 1. In-scope assets

Only entries explicitly approved in the table below are in scope.

| Asset / exact target | Environment | Allowed testing | Restrictions / notes |
|---|---|---|---|
| `[APP_HOSTNAME]` | `[STAGING/PRODUCTION]` | `[E.G. MANUAL WEB APP TESTING]` | `[TEST ACCOUNT / RATE LIMIT / NOTES]` |
| `[API_BASE_URL_AND_PATHS]` | `[STAGING/PRODUCTION]` | `[E.G. AUTHORIZATION AND INPUT VALIDATION]` | `[NOTES]` |
| `[PUBLIC_MCP_ENDPOINT_IF_ANY]` | `[ENVIRONMENT]` | `[ONLY IF EXPLICITLY AUTHORIZED]` | `[NOTES]` |

Delete rows that are not applicable. Do not add a target until SAFE controls it or has written authorization from its owner.

## 2. Explicitly out of scope by default

Unless an exact asset and activity are added above:
- Private GitHub repositories, source code, CI/CD, build systems, package registries, and developer accounts.
- Internal networks, VPNs, employee devices, corporate email, identity providers, and administrative consoles.
- Production databases, backups, object storage, logs, monitoring, and secrets stores.
- Customer-managed deployments, customer data, customer accounts, and tenant environments.
- Third-party SaaS, cloud-provider infrastructure, payment processors, identity providers, analytics, and other vendor services.
- Domains, IP addresses, subdomains, and services not listed in the in-scope table.
- Mobile apps, desktop apps, extensions, downloadable installers, or firmware unless explicitly listed.
- Physical facilities, social engineering, phishing, and denial-of-service testing.

## 3. Prohibited techniques

The following are prohibited even when the target is in scope:
- Denial-of-service, load/stress testing, resource exhaustion, or availability-impacting tests.
- Destructive actions, data deletion, data modification, or persistence.
- Accessing or collecting another user's data.
- Credential stuffing, password spraying, or brute-force attacks.
- Phishing, social engineering, physical attacks, malware, or backdoors.
- Pivoting to out-of-scope systems or testing third-party infrastructure.
- Automated scanning at a rate that may affect service. SAFE may set a stricter rate limit in an asset entry.

## 4. Test accounts

- Approved test account process: `[HOW TO REQUEST OR CREATE A TEST ACCOUNT]`
- Permitted roles: `[ROLES]`
- Test data restrictions: use synthetic data only.
- Do not use customer accounts or identities.

If SAFE does not provide test accounts, researchers may use accounts they personally own only where the relevant asset entry permits it.

## 5. Rate limits and operating windows

- Maximum request rate: `[REQUESTS PER SECOND / MINUTE]`
- Automated scanning: `[PROHIBITED / ALLOWED WITH LIMITS]`
- Testing window: `[TIME ZONE AND WINDOW, OR ANYTIME]`
- Emergency contact: `[SECURITY_CONTACT_EMAIL]`

If these fields are not completed, do not assume automated scanning or high-volume testing is allowed. Manual, low-impact testing remains subject to all other scope requirements.

## 6. Scope changes

Only a maintainer authorized by `[LEGAL_ENTITY_OR_PROJECT_OWNER]` may change scope. Changes must be committed to this file. A researcher should rely on the scope version available when testing begins and ask for clarification if a change is ambiguous.

## 7. Requesting clarification

Email `[SECURITY_CONTACT_EMAIL]` with the exact asset, proposed test, purpose, and expected impact. Wait for written approval before testing an asset or technique not already authorized.
