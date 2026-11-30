# Security Policy

## Reporting a security issue

Please do not publish active secrets, pre-shared keys, private network credentials or exploitable deployment details in a public issue.

When reporting a security-sensitive problem, provide the minimum information required to reproduce the issue and redact:

- IPsec PSKs
- passwords and API tokens
- private keys
- authentication material
- sensitive public/private addressing when disclosure would create risk

## Operational safety

Boghche is a network gateway and changes routing, IPsec, NAT and firewall state.

Before testing changes on a remote server:

- keep an independent recovery path
- preserve SSH access
- back up current network/firewall configuration
- verify the WAN interface name
- review generated routes and firewall rules
- test on a non-production gateway when possible

Boghche is designed to manage dedicated firewall chains rather than replace unrelated administrator rules or global firewall policies.
