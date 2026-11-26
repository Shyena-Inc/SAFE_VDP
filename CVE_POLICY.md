# SAFE CVE Coordination Policy

## 1. Purpose

This policy explains when SAFE may coordinate a Common Vulnerabilities and Exposures (CVE) identifier for a confirmed vulnerability affecting a SAFE product or component.

A CVE ID is an identifier for a publicly disclosed vulnerability record. It is not a certification, severity score, proof of exploitability, or reward.

## 2. When SAFE may seek a CVE

SAFE will consider requesting or coordinating a CVE when:
- A vulnerability is confirmed and has a meaningful security impact.
- The affected product or component is identifiable.
- Affected versions or commit ranges can be described with reasonable confidence.
- The issue is distinct enough to warrant a separate vulnerability record.
- Sufficient information is available to prepare an accurate record.

Not every bug, hardening recommendation, configuration issue, duplicate, or informational finding qualifies. The CVE Program or relevant CNA determines whether its criteria are met.

## 3. Who requests the CVE

SAFE may:
1. Work with a CNA authorized for the affected product or vendor.
2. Submit a request through an applicable CNA's process.
3. Use the CVE Program's published CNA-of-Last-Resort process where appropriate.

SAFE must not claim to be a CNA unless it has been formally authorized as one. A VDP does not make SAFE a CNA.

Official information:
- CVE Program: https://www.cve.org/
- Request a CVE ID: https://www.cve.org/ResourcesSupport/RequestCVEID
- CNA information: https://www.cve.org/PartnerInformation/ListofPartners

Confirm the current process and eligibility directly with the CVE Program or relevant CNA before submitting.

## 4. Information to prepare

For a CVE request, SAFE should prepare:
- Product and component name.
- Vendor or project name.
- A concise vulnerability description.
- Affected versions and fixed versions, or affected commit range.
- Vulnerability type and CWE, if known.
- Impact and attack prerequisites.
- CVSS version, vector, and score, if assessed.
- References such as a security advisory, patch, or release notes.
- Disclosure status and any coordination constraints.

Do not include credentials, personal data, customer data, or exploit details beyond what is necessary for an accurate record.

## 5. CVE assignment and publication

A CVE ID is not guaranteed. Assignment, reservation, publication, and record content are controlled by the CVE Program and the applicable CNA. SAFE will not invent, pre-announce, or represent a requested or reserved identifier as a published CVE.

Before publication, verify:
- The identifier is real and associated with the vulnerability.
- Product naming and affected versions are accurate.
- The advisory and references are consistent.
- The remediation and mitigation guidance is available.
- The disclosure timing has been coordinated where practicable.

## 6. SAFE advisory identifiers

SAFE may issue internal or public advisory identifiers in this format:

`SAFE-SA-YYYY-NNNN`

Example format only: `SAFE-SA-2026-0001`

A SAFE-SA identifier is a SAFE advisory reference, **not** a CVE ID. SAFE may publish an advisory without a CVE where appropriate.

## 7. Researcher communication

SAFE will inform the reporter, where appropriate, whether it intends to seek a CVE and may request technical details needed for the record. SAFE will not disclose the researcher's identity without consent unless legally required.

## 8. Contact

`[SECURITY_CONTACT_EMAIL]`
