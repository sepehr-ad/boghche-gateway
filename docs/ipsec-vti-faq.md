# IPsec/VTI FAQ for StrongSwan, Ubuntu, Debian and FortiGate

## Why is my IPsec tunnel established but no traffic passes?

An established IKE/CHILD_SA proves negotiation succeeded, not that routing, XFRM policy, VTI marks, NAT and firewall forwarding are correct.

Start with:

```bash
ipsec statusall
ip -s xfrm state
ip xfrm policy
tcpdump -ni eth0 'ip proto 50'
tcpdump -ni vti0
```

See the full [troubleshooting guide](ipsec-vti-troubleshooting.md).

## Why does ESP reach eth0 but nothing appears on vti0?

Check:

- XFRM state/policy marks
- VTI key
- `disable_policy=1`
- `rp_filter=0`
- StrongSwan `forecast`
- StrongSwan `connmark`
- stale Netfilter ESP MARK rules

Boghche disables `forecast` and `connmark` in VTI mode.

## Why do only some HTTPS sites fail through IPsec?

This is often a packet-size problem rather than an IKE problem.

Check VTI MTU and TCP MSS:

```bash
ip link show vti0
iptables -t mangle -vnL BOGHCHE-MSS
```

Boghche defaults to MTU 1400 and MSS 1360.

## Why is route table 220 present?

StrongSwan may install routes in a dedicated table depending on configuration.

Boghche manages VTI routing itself and disables StrongSwan route installation in VTI mode, so a stale table-220 rule is not expected.

## Can the remote VTI IP itself access the Internet?

Yes, when NAT is enabled and firewall policy permits it.

Boghche automatically derives the peer source from `vti_remote` and handles it as a `/32`.

## Can I restrict a remote VTI peer to only one destination?

Yes.

Example:

```text
10.13.13.1/32 → 8.8.8.8/32 → allow
10.13.13.1/32 → any        → block
```

Use the Boghche firewall policy table rather than changing the global Linux firewall policy.

## Does Boghche flush the whole firewall?

No. Boghche is designed to own dedicated chains and avoid global firewall-table flushes.

## Is Boghche only for FortiGate?

No. The core is Linux StrongSwan + VTI/XFRM. FortiGate is a common peer and a documented interoperability use case, but the route-based design is not limited to one vendor.
