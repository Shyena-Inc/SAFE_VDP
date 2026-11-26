# SAFE Security Research Policy

This policy explains the conditions under which SAFE welcomes security research.

## Research only where authorized

Before testing, confirm that the exact target appears in `SCOPE.md`. Scope entries may specify hostnames, application environments, API base paths, versions, test accounts, and permitted techniques. A broad reference to “SAFE” is not blanket authorization.

If scope is unclear, stop and ask `[SECURITY_CONTACT_EMAIL]` for written confirmation.

## Permitted research (only on listed in-scope assets)

Subject to `SCOPE.md`, researchers may:
- Review publicly accessible application behavior.
- Identify and validate security misconfigurations.
- Test authentication and authorization using accounts they own or SAFE-provided test accounts.
- Test input validation and application logic using non-destructive payloads.
- Demonstrate a vulnerability with the minimum proof necessary.
- Review public documentation and published client-side assets.

## Prohibited research

Do not:
- Conduct denial-of-service, load, stress, or resource-exhaustion testing.
- Run destructive, destructive-file, data-wiping, or persistence tests.
- Access, modify, download, or disclose data belonging to other users.
- Use phishing, vishing, smishing, social engineering, or physical attacks.
- Attack employees, customers, partners, or unrelated third parties.
- Install malware, backdoors, web shells, or persistence mechanisms.
- Pivot from an in-scope asset to an out-of-scope system.
- Brute-force credentials, perform password spraying, or test credential-stuffing lists.
- Circumvent rate limits or abuse automated functionality at scale.
- Test cloud-provider control planes, shared hosting infrastructure, or vendor services.
- Publish exploit details or sensitive evidence before coordinated disclosure.

## Testing accounts and data

Use only your own accounts or test accounts explicitly supplied by SAFE. Do not create accounts using another person's identity. Do not use real customer information. Keep test data minimal and remove it when testing is complete, where safe and possible.

## Stop conditions

Stop immediately and notify SAFE if:
- You encounter personal, confidential, or customer data.
- You obtain access beyond your own account or authorized test account.
- You affect availability or observe unexpected service degradation.
- You discover that the target is not the asset listed in scope.
- Testing would require a prohibited technique.
- You suspect active exploitation or an incident.

## Private repositories

SAFE's private Git repositories are excluded by default. Do not attempt to access them, enumerate private repository contents, exploit repository permissions, or solicit credentials. Any source-code review must be separately authorized in writing and must specify the repository, access level, duration, and handling requirements.

## Questions

Contact `[SECURITY_CONTACT_EMAIL]`. Written authorization is required for any exception.
