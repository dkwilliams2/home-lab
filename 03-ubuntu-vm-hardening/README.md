# Lab 03: Ubuntu VM Hardening

**Status: Milestone 1 (build and security design). Verification evidence will be added as each control is applied.**

I built an Ubuntu 24.04 LTS virtual machine in VirtualBox and designed account security controls for it. Every control is tied back to my situation: one administrator, a VM on NAT, and limited resources. This document will grow with each milestone as I add more controls.

## Contents

- [Purpose](#purpose)
- [Host system](#host-system)
- [Hypervisor](#hypervisor)
- [VM configuration](#vm-configuration)
- [Ubuntu installation](#ubuntu-installation)
- [Security design](#security-design)
- [Account security controls](#account-security-controls)
- [Roadmap](#roadmap)

## Purpose

The VM gives me a safe, isolated place to practice Linux administration, write and test scripts, and run security tools without putting my main Windows computer at risk. With snapshots I can experiment freely and roll back mistakes.

I chose **Ubuntu 24.04 LTS** because it is beginner friendly, has a large support community, and receives five years of security updates as an LTS release. Many cloud servers and security tools run on Ubuntu or other Debian-based distributions, so these skills transfer directly.

## Host system

| Component | Specification | Why it matters for the VM |
|-----------|---------------|---------------------------|
| OS | Windows 11 Home, 64-bit | Fully supported by VirtualBox and can run a 64-bit Ubuntu guest. On an x64 Windows host, VirtualBox is the right hypervisor (UTM is only needed on Apple Silicon Macs). |
| CPU | AMD Ryzen 5 7600 (6 cores, 12 threads) | AMD-V hardware virtualization lets the VM run efficiently. Giving the VM 2 vCPUs has no noticeable effect on the host. |
| Memory | 32 GB DDR5 | Room to give the VM 4 GB now and more later for heavier tools. |
| Storage | 4 TB M.2 SSD | Fast storage for the virtual disk, with plenty of space for snapshots. |
| Graphics | NVIDIA GeForce RTX 3060 Ti | Not passed through; Ubuntu uses VirtualBox's virtual display adapter. |
| Network | Realtek adapter | The VM uses VirtualBox NAT, so it reaches the internet but is not reachable from my home network. |

## Hypervisor

I chose **Oracle VirtualBox**: it's free, runs well on Windows 11, supports many Linux distributions, and has the two security features I rely on most, snapshots and built-in disk image encryption.

1. Download the Windows hosts package from https://www.virtualbox.org/wiki/Downloads.
2. Run the installer, accept the license, choose a location, and finish.
3. Open VirtualBox.

![VirtualBox Manager](screenshots/01-virtualbox-manager.png)
*Figure 1. VirtualBox Manager.*

## VM configuration

1. Download the Ubuntu 24.04 LTS desktop ISO from https://ubuntu.com/download/desktop.
2. In VirtualBox, click **New**, name the VM, and select the ISO.

   ![Creating a new VM](screenshots/02-new-vm.png)
   *Figure 2. Creating a new virtual machine and selecting the Ubuntu ISO.*

3. Allocate virtual hardware. Ubuntu 24.04 Desktop's minimum requirements are a 2 GHz dual-core CPU, 4 GB of RAM, and 25 GB of storage.

   ![VM hardware settings](screenshots/03-vm-hardware.png)
   *Figure 3. Virtual hardware in the New VM wizard.*

   | Setting | Value | Justification |
   |---------|-------|---------------|
   | Base memory | 4096 MB (4 GB) | Ubuntu's minimum. Only 1/8 of the host's 32 GB, so the host stays responsive. |
   | CPUs | 2 | Ubuntu calls for a dual-core CPU. The wizard defaulted to 1, so I raised it to 2 in Step 4. Uses 2 of 12 host threads. |
   | Disk | 25 GB, dynamically allocated | Meets Ubuntu's minimum, and dynamic allocation only uses host space as the VM fills it. This is tight once security tools are added, so I plan to expand it to 50 GB before later milestones. |
   | Network | NAT (default) | Internet access for updates while hidden from other devices on my network, reducing attack surface. |

4. Before first boot, open **Settings → System → Processor** and set Processors to **2**.

## Ubuntu installation

1. Select the VM and click **Start** to boot from the ISO.

   ![Starting the VM](screenshots/04-start-vm.png)
   *Figure 4. Starting the VM from VirtualBox Manager.*

2. In the boot menu, choose **Try or Install Ubuntu**.

   ![GRUB boot menu](screenshots/05-grub-menu.png)
   *Figure 5. Ubuntu boot menu (GRUB).*

3. In the installer, choose:
   1. **Internet connection:** wired
   2. **Try or install:** Install Ubuntu
   3. **Type of installation:** Interactive
   4. **Applications:** Default selection. Avoids software I don't need (least functionality).
   5. **Optimize your computer:** leave both boxes unchecked, keeping third-party drivers and codecs off unless needed.
   6. **Disk setup:** Erase disk and install Ubuntu. This only erases the VM's virtual disk.
   7. **Account:** a username and a strong password of at least 12 characters (see Decision 2).
   8. **Time zone:** set correctly, because log timestamps are used to investigate security events.
   9. Remove the installation media when prompted and restart.
4. After first login, skip the optional setup screens and shut down the VM.
5. In VirtualBox, open **Snapshots**, click **Take**, and name it `Fresh Ubuntu Install`. I take a new snapshot before each milestone's changes (for example, `Before PAM changes`).

   ![Snapshot](screenshots/06-snapshot.png)
   *Figure 6. Taking the "Fresh Ubuntu Install" snapshot.*

## Security design

These controls are based on my situation rather than generic best practice:

| Factor | My situation | How it shapes my decisions |
|--------|--------------|----------------------------|
| Purpose | Cybersecurity coursework: labs, scripting, testing security tools | I'll run unfamiliar tools and scripts, so I need least privilege, logging, and rollback. |
| Users | One admin (me) plus a standard test account, `analyst` | Controls are sized for a single admin. `analyst` lets me prove each control blocks a non-admin user. |
| Host | Windows 11 Home on a personal desktop | The VM is only as safe as the host. Account controls protect the VM from the inside; snapshots handle recovery. |
| Resources | 4 GB RAM, 2 CPUs, 25 GB disk | Built-in Linux tools (PAM, user/group management, system logs) instead of heavy security software. |
| Network exposure | VirtualBox NAT, nothing listening for outside connections | The main threats are inside the VM (other accounts, tools I run), so I focus on permissions and least privilege before network controls. |

> **Safety first:** before applying any of these, I take a VirtualBox snapshot. Before editing PAM files, I keep a second terminal open with `sudo -i`. A PAM mistake can lock me out, and an open root shell lets me undo it.

## Account security controls

My account is the only one with sudo rights, so if its password were guessed or cracked, the attacker would have full control of the VM. These controls make that account harder to compromise and record any attempts.

### Decision 1: Separate standard test account and group

**Plan:** Create a non-admin account `analyst` and a group `projects`. Keep my account as the only member of `sudo`.

**Why:** A second, unprivileged account lets me test that password, lockout, permission, and sudo restrictions actually work against a non-admin. It also gives me a lower-privilege account for running untrusted tools later.

```bash
sudo adduser analyst              # standard user, NOT added to sudo
sudo groupadd projects
sudo usermod -aG projects analyst
sudo usermod -aG projects "$USER"
id analyst                        # verify: no 'sudo' group listed
getent group sudo                 # verify: only my account is listed
```

### Decision 2: Password strength

**Plan:** Minimum 12 characters with at least one uppercase letter, lowercase letter, digit, and symbol, enforced for root too.

**Why:** Twelve characters with mixed types makes guessing and offline cracking far harder. My admin password protects everything on the VM, so it's the most important control I have.

```bash
sudo apt install libpam-pwquality
sudo nano /etc/security/pwquality.conf
# minlen = 12
# ucredit = -1
# lcredit = -1
# dcredit = -1
# ocredit = -1
# enforce_for_root

sudo passwd analyst               # test: a weak password is rejected
```

### Decision 3: Password aging and history

**Plan:** Passwords expire after 90 days, can't be changed again for 1 day, and users are warned 7 days before expiry. The last 5 passwords can't be reused.

**Why:** Expiration limits how long a leaked password stays useful. The 1-day minimum and reuse history stop someone from cycling back to an old password. I chose 90 days rather than 30 because very frequent changes push people toward weaker, predictable passwords.

```bash
sudo nano /etc/login.defs
# PASS_MAX_DAYS 90
# PASS_MIN_DAYS 1
# PASS_WARN_AGE 7

# login.defs only applies to NEW accounts; apply to existing ones:
sudo chage -M 90 -m 1 -W 7 "$USER"
sudo chage -M 90 -m 1 -W 7 analyst
sudo chage -l analyst             # verify
```

Password history goes in `/etc/pam.d/common-password`, **after** the `pam_pwquality.so` line and **directly before** the `pam_unix.so` line:

```
password required pam_pwhistory.so remember=5 use_authtok
```

### Decision 4: Account lockout and no empty passwords

**Plan:** Lock an account for 15 minutes after 5 failed logins. Remove `nullok` so no account can log in with an empty password, and confirm every account has one.

**Why:** Lockout stops repeated guessing, and 5 attempts is generous enough that my own typos won't lock me out. A temporary lock matters because I'm the only admin: if a permanent lock hit my account, nobody could unlock it.

```bash
sudo nano /etc/security/faillock.conf
# deny = 5
# unlock_time = 900
```

`/etc/pam.d/common-auth` (auth section):

```
auth required                   pam_faillock.so preauth
auth [success=1 default=ignore] pam_unix.so
auth [default=die]              pam_faillock.so authfail
auth sufficient                 pam_faillock.so authsucc
auth requisite                  pam_deny.so
auth required                   pam_permit.so
```

`/etc/pam.d/common-account` (add at the end):

```
account required pam_faillock.so
```

Remove `nullok` from the `pam_unix.so` lines in **both** `common-auth` and `common-password`, then check:

```bash
sudo awk -F: '($2 == "") {print $1}' /etc/shadow   # should print nothing
sudo passwd -S root                                # 'L' = root password is locked
```

### Decision 5: Log and audit login activity

**Plan:** Review authentication logs, failed-login counters, and login history regularly, and later automate a weekly summary.

**Why:** The controls above only help if I notice when they're triggered. Ubuntu already records this, so reviewing it costs nothing extra.

```bash
su - analyst                                  # enter a wrong password several times
sudo faillock --user analyst                  # shows the failed attempts
sudo faillock --user analyst --reset          # clear the lock after testing
sudo grep -i "authentication failure" /var/log/auth.log | tail
last -n 10                                    # recent successful logins
sudo lastb -n 10                              # recent failed logins
```

## Roadmap

| Milestone | Focus | Status |
|-----------|-------|--------|
| 1 | VM build and account security design | Done |
| 1b | Apply Decisions 1–5 and add verification screenshots | Next |
| 2+ | Further controls (e.g. SSH hardening, ufw, auditd, automatic security updates, weekly login report script) | Planned |
