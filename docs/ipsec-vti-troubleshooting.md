# IPsec/VTI Troubleshooting: Tunnel Is Up but Traffic Is Not Passing

An IKEv2 tunnel can show `ESTABLISHED` and a CHILD_SA can show `INSTALLED` while user traffic still fails.

This guide is for searches such as:

- IPsec tunnel up but no traffic
- StrongSwan established but no packets
- VTI no traffic
- XFRM policy mismatch
- ESP arrives but VTI empty
- StrongSwan FortiGate tunnel no traffic
- IPsec HTTPS sites not opening

The goal is to locate exactly where packets stop.

## 1. Confirm the control plane

```bash
ipsec statusall
```

Look for:

```text
Security Associations (1 up, 0 connecting)
ESTABLISHED
INSTALLED, TUNNEL
```

An established SA only proves negotiation succeeded. It does not prove forwarding works.

## 2. Check IPsec byte counters

```bash
ipsec statusall | grep -E 'ESTABLISHED|INSTALLED|bytes_i|bytes_o'
```

If both `bytes_i` and `bytes_o` remain zero while clients are generating traffic, investigate the XFRM/VTI path before NAT or application-layer troubleshooting.

## 3. Check whether ESP reaches the Linux gateway

```bash
tcpdump -ni eth0 -vv 'host <PEER_PUBLIC_IP> and (ip proto 50 or udp port 500 or udp port 4500)'
```

If ESP packets arrive, the remote peer and underlay path are reaching the gateway.

Compare the inbound ESP SPI shown by tcpdump with:

```bash
ip -s xfrm state
```

## 4. Check whether decrypted traffic appears on VTI

In a second terminal:

```bash
tcpdump -ni vti0
```

Interpretation:

- ESP on `eth0`, traffic on `vti0`: decryption/VTI path works.
- ESP on `eth0`, nothing on `vti0`: inspect XFRM marks, policies and StrongSwan plugins.
- traffic on `vti0`, nothing leaving WAN: inspect routing, forwarding and NAT.

## 5. Inspect XFRM state and policy

```bash
ip -s xfrm state
ip xfrm policy
cat /proc/net/xfrm_stat
```

For Boghche VTI mode, the policy mark must match the VTI key.

Typical value:

```text
0x2a = decimal 42
```

Do not treat a large cumulative XFRM counter as proof of a current problem. Sample it over time:

```bash
A=$(awk '/XfrmInTmplMismatch/{print $2}' /proc/net/xfrm_stat)
sleep 20
B=$(awk '/XfrmInTmplMismatch/{print $2}' /proc/net/xfrm_stat)
echo "Delta=$((B-A))"
```

A zero delta means no new mismatch occurred during that interval.

## 6. Check StrongSwan forecast and connmark plugins

For a Boghche VTI deployment:

```bash
ipsec statusall | grep 'loaded plugins'
```

`forecast` and `connmark` should not be loaded.

Boghche disables both in VTI mode.

Why this matters: Netfilter MARK rules created outside the VTI lifecycle can interfere with XFRM policy matching and prevent encrypted traffic from reaching the VTI interface.

Inspect legacy mangle rules:

```bash
iptables-legacy -t mangle -vnL --line-numbers
```

A suspicious pattern is an ESP-specific MARK rule matching the current peer, local public IP and current inbound SPI.

Do not blindly flush complete mangle chains on a production gateway. Boghche cleans only rules that match its own known VTI/peer context.

## 7. Check VTI configuration

```bash
ip -d link show vti0
sysctl net.ipv4.conf.vti0.rp_filter
sysctl net.ipv4.conf.vti0.disable_policy
```

Expected Boghche values:

```text
MTU              1400
rp_filter        0
disable_policy   1
VTI key          42
```

## 8. Check routing

```bash
ip rule
ip route show table vti
ip route
```

Boghche owns routing table 200 named `vti`.

A stale StrongSwan table-220 rule is not expected in Boghche VTI mode.

Check:

```bash
ip rule | grep 220
ip route show table 220
```

## 9. Check forwarding and NAT

```bash
iptables -vnL BOGHCHE-FORWARD
iptables -t nat -vnL BOGHCHE-POSTROUTING
```

Counters should increase when tunnel traffic crosses the gateway.

If VTI traffic exists but these counters stay at zero, inspect the firewall backend and packet path.

## 10. Check MTU/MSS when only some sites fail

A classic PMTU symptom is:

- ping works
- some web sites work
- some HTTPS connections stall
- IPsec byte counters increase normally

Boghche uses:

```text
VTI MTU 1400
TCP MSS 1360
```

Check:

```bash
ip link show vti0
iptables -t mangle -vnL BOGHCHE-MSS
```

If MSS counters increase and previously failing sites start working, the problem was likely packet sizing rather than IKE negotiation.

## Fast diagnosis matrix

| Observation | Most likely area |
|---|---|
| No ESP on WAN | remote peer, routing, firewall or underlay |
| ESP arrives, VTI empty | XFRM/VTI mark, policy or plugin conflict |
| VTI receives traffic, WAN does not | routing/firewall/NAT |
| WAN sends traffic, no return | upstream/NAT/remote destination |
| Most traffic works, some HTTPS stalls | MTU/MSS/PMTU |
| XFRM counter is large but delta is zero | historical counter, not current failure |

## Related guide

See [StrongSwan + FortiGate route-based IPsec with VTI](strongswan-fortigate-vti-ipsec.md).
