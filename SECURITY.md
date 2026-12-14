# Security policy

## Report a vulnerability

Do not open a public issue for a security problem.

Report it privately:

- Use **Report a vulnerability** on the Security tab of the affected repository, or
- Send an email to admin@writence.com with the subject `Security: <repository>`.

Include the affected version or commit, the steps to reproduce and the expected and actual result. Use synthetic certificates and test keys only. Never send real manuscripts, real certificates or private keys.

We confirm receipt within 3 working days. We share our assessment and a fix plan within 10 working days. We credit the reporter in the release notes unless you prefer otherwise.

## Scope

- A verifier accepts an invalid signature, an ineligible key or a mismatched file.
- A verifier rejects a valid record that follows the specification.
- The specification allows two readings of the same bytes.
- A verifier follows links, reads files it was not given or exceeds its stated size limits.

## Supported versions

Only the latest release of each repository receives fixes.
