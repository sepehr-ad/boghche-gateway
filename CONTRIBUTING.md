# Contributing to Boghche Gateway

Thanks for helping improve Boghche Gateway.

Boghche focuses on practical IPsec gateway engineering: StrongSwan, IKEv2, VTI/XFRM, Linux routing, NAT, firewall policy and operational troubleshooting.

## Good contributions

Useful contributions include:

- reproducible StrongSwan/VTI bugs
- FortiGate interoperability findings
- Ubuntu/Debian compatibility fixes
- XFRM or routing diagnostics
- MTU/MSS improvements
- firewall/NAT safety improvements
- documentation based on tested deployments
- clearer operational workflows

## Before opening a bug

Please include enough evidence to locate the packet path.

Useful output:

```bash
ipsec statusall
ip -d link show
ip rule
ip route
ip route show table vti
ip -s xfrm state
ip xfrm policy
cat /proc/net/xfrm_stat
iptables -S
iptables -t nat -S
iptables -t mangle -S
```

For traffic-path issues, packet captures are especially useful:

```bash
tcpdump -ni <wan-interface> 'ip proto 50 or udp port 500 or udp port 4500'
tcpdump -ni vti0
```

Remove secrets, PSKs and any private information before posting logs.

## Pull requests

Keep changes focused.

For shell changes:

```bash
bash -n install.sh
bash -n bin/boghche
bash -n lib/engine.sh
bash -n lib/ipsec.sh
```

Do not introduce broad firewall flushes or changes to global firewall policies unless the change is explicitly required and documented.

Boghche should manage its own chains and runtime objects.

## Documentation

Documentation should describe tested behavior and include commands that operators can verify.

Prefer problem-oriented titles such as:

- IPsec tunnel is up but no traffic passes
- StrongSwan VTI with FortiGate
- ESP reaches the gateway but VTI is empty
- HTTPS stalls over IPsec because of MTU/MSS

These titles make the documentation easier to find and more useful to operators.
