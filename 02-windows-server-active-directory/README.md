# Lab 02: Windows Server and Active Directory

**Status: planned**

Build a domain controller and join the Windows 11 VM from Lab 01 to the domain.

## Plan

1. Install Windows Server (evaluation ISO) as `DC01` with a static IP of 10.10.10.10.
2. Add the AD DS role and promote the server to a domain controller for a new forest, e.g. `lab.local`.
3. Confirm DNS is installed and working on the DC.
4. Add the DHCP role and create a scope for 10.10.10.100 - 10.10.10.200.
5. Create OUs (e.g. `Staff`, `IT`, `Computers`), users, and security groups.
6. Join the Windows 11 VM to the domain and log in as a domain user.
7. Create and test a Group Policy Object (e.g. drive mapping, password policy, or blocking Control Panel).

## Verification ideas

- `nslookup lab.local` and `nltest /dsgetdc:lab.local` from the client
- `gpresult /r` on the client to show the GPO applied
- Screenshots of ADUC with the OU structure, and the client logged in as a domain user

Use [`../templates/lab-template.md`](../templates/lab-template.md) when writing this up.
