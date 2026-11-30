# Ubuntu/Debian IPsec Internet Gateway with StrongSwan and VTI

Boghche can turn an Ubuntu or Debian server into a route-based IPsec gateway that receives traffic from a remote VPN peer and forwards selected networks to the Internet.

This guide targets searches such as:

- Ubuntu IPsec gateway
- Debian StrongSwan gateway
- route Internet through IPsec tunnel
- StrongSwan NAT VTI
- FortiGate Internet through Linux IPsec
- VPN gateway source NAT Linux

## What the gateway does

```text
Remote network
     |
 FortiGate / VPN peer
     |
    IPsec
     |
   vti0
     |
 Boghche Gateway
     |
  NAT / firewall
     |
  eth0 / Internet
```

The design has four separate responsibilities:

1. StrongSwan negotiates IKEv2 and ESP.
2. VTI/XFRM provides the encrypted route-based interface.
3. Linux policy routing selects the correct path.
4. Boghche-managed firewall and NAT chains control Internet access.

## Managed NAT sources

New Boghche configurations can NAT these common private networks by default:

```text
192.168.0.0/16
172.16.0.0/16
172.18.0.0/16
10.20.30.2/32
```

The configured VTI peer address is also added automatically as a `/32`.

Example:

```text
Local VTI   10.13.13.2/30
Remote VTI  10.13.13.1
```

The remote VTI source becomes:

```text
10.13.13.1/32
```

This allows the peer tunnel address itself to use Internet NAT when firewall policy permits it.

## Restricting the VTI peer to one Internet destination

A useful gateway policy is allowing the remote tunnel IP to reach only a selected resolver.

Example requirement:

```text
10.13.13.1 may reach 8.8.8.8
10.13.13.1 may not reach other destinations
```

A Boghche policy can be represented as:

```text
Source          Destination   Protocol  Port  Action
10.13.13.1/32  8.8.8.8/32    any       any   allow
10.13.13.1/32  any            any       any   block
```

Rules are evaluated top to bottom.

Return traffic in `RELATED,ESTABLISHED` state is accepted before the source-specific policy.

Boghche keeps these rules inside dedicated managed chains instead of changing the global firewall policy.

## Verify NAT

```bash
iptables -t nat -vnL BOGHCHE-POSTROUTING
```

Generate traffic from the remote network and confirm the expected source rule increments.

## Verify forwarding policy

```bash
iptables -vnL BOGHCHE-FORWARD
```

The policy table is persistent in Boghche configuration and is recreated after service restart or reboot.

## Verify tunnel traffic

```bash
tcpdump -ni vti0
tcpdump -ni eth0
```

For a working Internet flow you should be able to trace the same connection:

```text
remote source
→ vti0
→ Boghche policy
→ source NAT
→ eth0
→ Internet
```

and the return path in reverse.

## MTU/MSS

Internet forwarding through IPsec adds encapsulation overhead.

Boghche defaults to:

```text
VTI MTU 1400
TCP MSS 1360
```

This avoids common cases where the VPN is up and simple traffic works but larger TCP/HTTPS sessions stall.

## Related guides

- [StrongSwan + FortiGate route-based IPsec with VTI](strongswan-fortigate-vti-ipsec.md)
- [IPsec/VTI troubleshooting](ipsec-vti-troubleshooting.md)
