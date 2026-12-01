# Security Policy

## Reporting a Vulnerability

Please report security vulnerabilities privately through GitHub Private Vulnerability Reporting:

- [Open a private security advisory](https://github.com/frdminc/fiefd/security/advisories/new)

Please do **not** open public issues for suspected security vulnerabilities, credential boundary bypasses, or signature/verification defects.

## Scope & Trust Boundaries

`frdminc/fiefd` currently holds the consolidation architecture, deduplication analysis, shared-submodule plans, and VM-less host-native configuration specifications for the Freedom Included Electronics Fleet ecosystem. It does not store live inventories, host secrets, keys, or private site overlays.

Security-sensitive runtime components referenced by this plan maintain their own advisories and verification boundaries (such as [`frdminc/sudo-secretspec`](https://github.com/frdminc/sudo-secretspec/security/advisories/new) for privilege-separated secret mediation and [`frdminc/tendcf`](https://github.com/frdminc/tendcf) for signed goal files and device-side consent validation).
