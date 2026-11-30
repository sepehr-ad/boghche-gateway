# StrongSwan + FortiGate Route-Based IPsec with VTI on Ubuntu/Debian

This guide describes the design used by Boghche Gateway for a route-based IKEv2 IPsec tunnel between a Linux StrongSwan gateway and a FortiGate peer.

It is useful when you are searching for:

- StrongSwan FortiGate VTI
- Ubuntu FortiGate IPsec tunnel
- route-based IPsec Linux FortiGate
- StrongSwan VTI IKEv2
- FortiGate to Linux site-to-site VPN

## Architecture

A typical deployment looks like this:

```text
Remote LAN / FortiGate
        |
     FortiGate
   public peer IP
        |
   IKEv2 / ESP
        |
Ubuntu or Debian
StrongSwan + VTI
        |
    Internet/LAN
```

Boghche uses a Linux VTI interface associated with the same XFRM mark used by the IPsec CHILD_SA.

Typical defaults:

```text
VTI interface   vti0
VTI mark/key    42
VTI MTU         1400
TCP MSS         1360
IKE             IKEv2
Selectors       0.0.0.0/0 <-> 0.0.0.0/0
```

## Why 0.0.0.0/0 selectors are used

For route-based VPNs, the IPsec policy is intentionally broad while Linux routing decides which traffic enters the VTI interface.

This separates:

- encryption policy
- routing policy
- NAT policy
- firewall policy

The VTI key and the StrongSwan/XFRM mark must match.

## StrongSwan settings used by Boghche

The generated connection keeps the VTI design simple:

```text
keyexchange=ikev2
type=tunnel
leftsubnet=0.0.0.0/0
rightsubnet=0.0.0.0/0
mark=42
installpolicy=yes
```

Boghche also disables StrongSwan route installation for VTI mode because Boghche manages routing itself.

## Important StrongSwan plugin behavior

For VTI mode, Boghche disables:

```text
connmark
forecast
```

The reason is operational: these plugins can install Netfilter mark handling that conflicts with a VTI/XFRM design where Boghche owns the tunnel mark and routing lifecycle.

Boghche manages these plugin configuration files directly and preserves the original files for restoration.

## Linux VTI requirements

The VTI interface is created with the local and remote public IPs:

```bash
ip link add vti0 type vti local <LOCAL_PUBLIC_IP> remote <FORTIGATE_PUBLIC_IP> key 42
ip addr add <LOCAL_VTI_IP/CIDR> dev vti0
ip link set vti0 up
ip link set vti0 mtu 1400
```

For the VTI interface:

```bash
sysctl -w net.ipv4.conf.vti0.rp_filter=0
sysctl -w net.ipv4.conf.vti0.disable_policy=1
```

IP forwarding must also be enabled:

```bash
sysctl -w net.ipv4.ip_forward=1
```

## Routing model

Boghche creates a dedicated routing table named `vti`.

Remote networks are installed through `vti0`, and policy rules steer relevant sources and return traffic through the correct table.

Check the result with:

```bash
ip rule
ip route show table vti
ip route
```

## NAT for remote tunnel traffic

When Boghche is used as an Internet gateway, NAT can be enabled for managed source networks.

The configured VTI peer IP is also included automatically. For example:

```text
Local VTI:  10.13.13.2/30
Peer VTI:   10.13.13.1
```

Boghche can NAT:

```text
10.13.13.1/32
```

so traffic sourced directly from the FortiGate tunnel address can reach the Internet when policy allows it.

## MTU and MSS

An IPsec tunnel may establish successfully while HTTPS traffic stalls because encrypted traffic exceeds the usable path MTU.

Boghche defaults to:

```text
VTI MTU = 1400
TCP MSS = 1360
```

The MSS rule is applied to TCP SYN packets entering or leaving the VTI.

Check counters with:

```bash
iptables -t mangle -vnL BOGHCHE-MSS
```

## Verification

A healthy deployment should show:

```bash
ipsec statusall
ip -d link show vti0
ip xfrm state
ip xfrm policy
ip rule
ip route show table vti
```

During traffic tests:

```bash
tcpdump -ni eth0 'ip proto 50 or udp port 500 or udp port 4500'
tcpdump -ni vti0
```

If ESP reaches the WAN interface but no cleartext traffic appears on the VTI interface, continue with the [IPsec/VTI troubleshooting guide](ipsec-vti-troubleshooting.md).

## References

- StrongSwan route-based VPN documentation: https://docs.strongswan.org/docs/5.9/features/routeBasedVpn.html
- StrongSwan configuration documentation: https://docs.strongswan.org/docs/latest/config/strongswanConf.html
