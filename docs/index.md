# Boghche Gateway Documentation

Boghche Gateway is a StrongSwan-based IPsec gateway for Ubuntu and Debian with route-based VTI, IKEv2, policy routing, NAT, firewall policy management and operational diagnostics.

## Start here

- [StrongSwan + FortiGate route-based IPsec with VTI](strongswan-fortigate-vti-ipsec.md)
- [IPsec/VTI troubleshooting: tunnel up but traffic not passing](ipsec-vti-troubleshooting.md)
- [Ubuntu/Debian IPsec Internet gateway with StrongSwan](ubuntu-ipsec-gateway.md)
- [Common IPsec/VTI questions](ipsec-vti-faq.md)

## Topics covered

The documentation focuses on practical Linux IPsec gateway problems:

- StrongSwan IKEv2 site-to-site VPN
- Linux VTI interfaces
- FortiGate interoperability
- XFRM state and policy diagnostics
- ESP packet troubleshooting
- VTI MTU and TCP MSS
- source NAT for routed tunnel networks
- policy routing
- route table 220 conflicts
- StrongSwan forecast and connmark plugin conflicts
- restricted Internet access for VTI peers and remote subnets

## Install Boghche

```bash
curl -fsSL https://raw.githubusercontent.com/sepehr-ad/boghche-gateway/main/install.sh | sudo bash
sudo boghche
```

For a new tunnel, select:

```text
Tunnel
→ Configure / Apply Tunnel
```

The configuration is saved and applied in one workflow.
