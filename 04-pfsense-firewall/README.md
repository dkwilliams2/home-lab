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
