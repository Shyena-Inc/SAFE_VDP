# SAFE Vulnerability Reporting Guidelines

A clear report helps SAFE reproduce, prioritize, and remediate a vulnerability.

## 1. Where to report

Email: `[SECURITY_CONTACT_EMAIL]`  
Subject: `[SAFE Security Report] <short title>`

Do not submit unpatched vulnerability details in public GitHub issues, discussions, pull requests, or social media.

## 2. Suggested report format

### Summary
One or two sentences describing the issue.

### Affected asset
- Exact hostname, URL, API path, component, or product:
- Environment:
- SAFE version/build, if known:
- Affected account role:

### Vulnerability details
- Vulnerability class:
- Preconditions:
- Root cause, if known:
- Attack scenario:

### Steps to reproduce
Provide numbered, minimal steps. Include sanitized HTTP requests/responses or a small proof of concept where helpful. Use only accounts and data you are authorized to use.

### Impact
Explain what an attacker could realistically achieve, what security property is affected, and what privileges or user interaction are required.

### Evidence
Attach sanitized screenshots, logs, or recordings if necessary. Remove secrets, tokens, session cookies, personal data, and customer information.

### Suggested classification
- CWE, if known:
- CVSS version and vector, if known:
- Suggested severity:
- Known prerequisites or mitigations:

### Researcher details
- Preferred name or handle:
- Contact email:
- Public acknowledgment preference: yes / no
- Disclosure coordination preferences:

## 3. Proof-of-concept expectations

A proof of concept should be:
- Minimal and repeatable.
- Non-destructive.
- Limited to the in-scope asset.
- Free of real user data and live secrets.
- Sufficient to demonstrate the security impact.

Do not provide a weaponized exploit, persistence mechanism, mass-exploitation script, or proof that requires harming another user.

## 4. Sensitive data

Do not intentionally access or retain sensitive information. If it appears unexpectedly, stop, do not copy it, and notify SAFE with a description that avoids reproducing the data.

## 5. What to expect

SAFE aims to acknowledge within 3 business days and provide an initial triage assessment within 10 business days. These are targets, not guarantees. SAFE may ask for more information, consolidate duplicates, or determine that a report is out of scope or not a vulnerability.

## 6. Report quality

Reports are more actionable when they include:
- Affected asset and version.
- Clear prerequisites.
- Exact reproduction steps.
- Demonstrated impact rather than only a scanner output.
- Sanitized evidence.
- A suggested remediation, if known.

Automated scanner output without validation or demonstrated impact may be treated as informational.
