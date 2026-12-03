# Lab 05: Traffic Analysis with Wireshark

**Status: planned**

Capture and explain the traffic between the lab machines.

## Plan

1. Install Wireshark on the Windows client.
2. Capture a client boot and domain login, and identify DHCP (DORA), DNS queries to the DC, and Kerberos authentication.
3. Flush the DNS cache (`ipconfig /flushdns`), browse to a new site, and follow the DNS lookup and the TLS handshake.
4. Capture an SSH session to the Linux server and note what is and isn't visible when traffic is encrypted.
5. Generate a blocked connection through pfSense and find it in both Wireshark and the firewall log.

## Verification ideas

- Display filters used (e.g. `dhcp`, `dns`, `kerberos`, `tls.handshake`) with a screenshot of each
- A short table: protocol, port, what you saw, why it matters

Keep `.pcap` files out of the repo if they contain anything personal; screenshots are enough.

Use [`../templates/lab-template.md`](../templates/lab-template.md) when writing this up.
