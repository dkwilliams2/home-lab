# Lab 04: pfSense Firewall

**Status: planned**

Put a pfSense firewall in front of the lab so all VMs sit on an isolated internal network.

## Plan

1. Create a pfSense VM with two adapters: Adapter 1 on NAT (WAN), Adapter 2 on the internal network `LAB` (LAN).
2. Set the LAN interface to 10.10.10.1/24.
3. Move the other VMs onto the `LAB` internal network and point their gateways at 10.10.10.1.
4. Leave DHCP to the domain controller (disable pfSense's DHCP on LAN) or document which one you chose and why.
5. Write firewall rules, e.g. allow DNS only to the DC, allow HTTP/HTTPS out, block everything else, and log the blocks.
6. Optional: add a second internal network (e.g. `DMZ`) for the Linux web server and control traffic between the two.

## Verification ideas

- `tracert 8.8.8.8` from a client showing 10.10.10.1 as the first hop
- A blocked connection appearing in **Status → System Logs → Firewall**
- Screenshot of the rule set with a short explanation of each rule

Use [`../templates/lab-template.md`](../templates/lab-template.md) when writing this up.

## Prep: guided pfSense rules lab

Before building this lab myself, I worked through a guided pfSense CE 2.6.0 lab in a hosted environment (its LAN also uses 10.10.10.0/24).

### WAN: Block instead of Reject

Changed the **Block All In** rule on WAN from **Reject** to **Block**.

| Action | What the sender sees |
|--------|----------------------|
| Reject | A TCP RST or ICMP "unreachable" reply, which confirms a device is there |
| Block | Nothing; packets are silently dropped |

On an internet-facing interface, a silent drop gives scanners less to work with.

### LAN: block one host's web access

| Action | Protocol | Source | Destination port |
|--------|----------|--------|------------------|
| Block | TCP | 10.10.10.28 | 80 (HTTP) |
| Block | TCP | 10.10.10.28 | 443 (HTTPS) |

### Rule order

pfSense checks rules top-down and uses the first match. New rules land at the bottom, under **Default allow LAN to any**, so the allow rule would match first and the blocks would never fire. I selected both block rules and used the anchor (move) action to place them right under the Anti-Lockout rule:

```
1. Anti-Lockout Rule                   (pass)
2. Block 10.10.10.28 -> TCP/80         (block)
3. Block 10.10.10.28 -> TCP/443        (block)
4. Default allow LAN to any            (pass)
5. Default allow LAN IPv6 to any       (pass)
```

Changes are staged until **Apply Changes** is clicked.

### What I noticed

The port 80 rule came from a pre-existing blank rule whose destination was **WAN net**, while the new 443 rule defaulted to **any**. With WAN net, the rule only blocks web servers on the WAN subnet, not the wider internet. When I build this lab, both rules will use **any**.

### Takeaways

- A correct rule in the wrong position does nothing.
- **Implicit deny:** traffic that matches no rule is dropped, which is why LAN needs explicit allow rules.
- **Stateful filtering:** pfSense tracks connections (the *States* column), so return traffic for allowed sessions doesn't need its own rule.
- When editing an existing rule, check every field. Inherited values can change what it does.
