# Home Lab

A personal lab I'm building in Oracle VirtualBox to practice the skills used in help desk, system administration, and security roles. Each lab builds on the one before it, so together they form one small network: a Windows client, a domain controller, a Linux server, and a firewall, with traffic captured and analyzed between them.

## Roadmap

| # | Lab | Skills | Status |
|---|-----|--------|--------|
| 01 | [Windows 11 VM in VirtualBox](01-virtualbox-windows-vm/) | Virtualization, UEFI/BIOS settings, OS install, VM networking | In progress |
| 02 | [Windows Server and Active Directory](02-windows-server-active-directory/) | AD DS, DNS, DHCP, OUs, users and groups, Group Policy, domain join | Planned |
| 03 | [Ubuntu VM Hardening](03-ubuntu-vm-hardening/) | Ubuntu 24.04, least privilege, PAM (pwquality, pwhistory, faillock), password aging, auth log review | Milestone 1 done |
| 04 | [pfSense Firewall](04-pfsense-firewall/) | Network segmentation, firewall rules, NAT, internal networks | Planned (guided hosted lab done) |
| 05 | [Traffic Analysis with Wireshark](05-traffic-analysis-wireshark/) | Packet capture, DNS, DHCP, Kerberos, HTTP/TLS, spotting anomalies | Planned |
| 06 | [Wazuh SIEM](06-wazuh-siem/) | SIEM deployment, Linux and Windows agent enrollment, brute-force detection, threat hunting | Done (hosted lab) |

## Lab network (target)

```
                 Internet
                    |
            [ pfSense firewall ]
              WAN: NAT adapter
              LAN: 10.10.10.1/24 (VirtualBox internal network "LAB")
                    |
    +---------------+----------------+
    |               |                |
[ DC01 ]       [ WIN11-01 ]     [ UBUNTU-01 ]
Windows Server  Windows 11       Ubuntu Server
AD DS / DNS     Domain client    SSH / web server
10.10.10.10     DHCP             10.10.10.20
```

## Host machine

| Item | Value |
|------|-------|
| Hypervisor | Oracle VirtualBox |
| Host OS | Windows 11 Home, 64-bit |
| CPU / RAM | AMD Ryzen 5 7600 (6 cores, 12 threads) / 32 GB DDR5 |

## How each lab is documented

Every lab folder follows the same layout (see [`templates/lab-template.md`](templates/lab-template.md)):

- **Goal:** what the lab sets out to do
- **Setup:** VM settings and network layout
- **Steps:** what I configured
- **Verification:** commands I ran and what I saw, backed by screenshots in `screenshots/`
- **Troubleshooting:** what broke and how I fixed it
- **Takeaways:** what I learned

## Related

- [Packet Tracer Labs](https://github.com/dkwilliams2/Packet-Tracer-Labs-): Cisco networking labs (VLANs, trunking, SSH, subnetting, multi-site design)
- [GRC Risk Assessment](https://github.com/dkwilliams2/grc-risk-assessment-)
- [CTF Writeups](https://github.com/dkwilliams2/ctf-writeups)
