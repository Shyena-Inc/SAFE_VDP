# SAFE Vulnerability Disclosure Program

**Status:** Draft — complete all `[PLACEHOLDER]` fields and obtain legal/security review before publication.

SAFE welcomes good-faith security research that helps protect users and the systems that support SAFE. This repository is the public source of truth for SAFE's vulnerability disclosure rules, authorized testing scope, reporting process, and security advisories.

- **Report a vulnerability:** `[SECURITY_CONTACT_EMAIL]`
- **Program owner:** `[LEGAL_ENTITY_OR_PROJECT_OWNER]`
- **Official website:** `[SAFE_WEBSITE_URL]`
- **Last policy review:** `[YYYY-MM-DD]`

> **Important:** SAFE's source-code repositories are private and are not included in this program unless a specific repository is explicitly listed in `SCOPE.md` and written authorization is provided. A public VDP does not grant permission to access private repositories, internal systems, customer environments, or third-party services.

## Quick links

- [Security contact and reporting instructions](SECURITY.md)
- [Vulnerability Disclosure Policy](VULNERABILITY_DISCLOSURE_POLICY.md)
- [Research policy](SECURITY_RESEARCH_POLICY.md)
- [Safe harbor](SAFE_HARBOR.md)
- [In-scope assets and exclusions](SCOPE.md)
- [Reporting guidelines](REPORTING_GUIDELINES.md)
- [Coordinated disclosure](DISCLOSURE_POLICY.md)
- [CVE policy](CVE_POLICY.md)
- [Severity and response targets](policies/vulnerability-severity.md)
- [Researcher code of conduct](policies/researcher-code-of-conduct.md)

## What this program is

This is a **vulnerability disclosure program (VDP)**. It provides a defined channel for reporting security vulnerabilities and explains how SAFE will review and coordinate remediation. Unless a separate written offer says otherwise, this is **not a bug bounty** and does not promise monetary rewards.

## How to report

Send a report to **[SECURITY_CONTACT_EMAIL]**. Use the subject:

`[SAFE Security Report] <short vulnerability title>`

Include the affected asset, steps to reproduce, security impact, evidence, and any suggested remediation. Do not include real customer data, secrets, or unnecessary personal information. See [REPORTING_GUIDELINES.md](REPORTING_GUIDELINES.md).

## Program principles

1. Test only assets explicitly listed as in scope.
2. Use the least intrusive method that proves the issue.
3. Do not access, alter, delete, or disclose other users' data.
4. Do not perform denial-of-service, destructive, social-engineering, or physical attacks.
5. Stop testing and report immediately if you encounter sensitive data or affect service availability.
6. Keep vulnerability details confidential while SAFE investigates and coordinates a fix.
7. Follow applicable law and the policy documents in this repository.

## Important limitations

- Scope is limited to the exact assets and testing activities described in `SCOPE.md`.
- A hostname, IP address, vendor, integration, or service is not in scope merely because it is associated with SAFE.
- Third-party services are excluded unless their owner has explicitly authorized testing and SAFE has listed that authorization here.
- The safe-harbor statement is a statement of SAFE's intended response to good-faith research; it cannot override applicable law or bind third parties.
- SAFE may update this program prospectively. A material change will be recorded in the repository history.

## Policy changes

Please review the policy files before testing. If any wording conflicts, the narrower testing permission and the specific scope entry control. If you are unsure whether an action is permitted, ask SAFE at `[SECURITY_CONTACT_EMAIL]` and wait for written authorization.

## Acknowledgments

With the reporter's permission, SAFE may recognize contributors in its security acknowledgments. Recognition is discretionary and is not a reward entitlement.
