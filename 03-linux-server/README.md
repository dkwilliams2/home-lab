# Lab 03: Linux Server

**Status: planned**

Add an Ubuntu Server VM to the lab network and manage it remotely.

## Plan

1. Install Ubuntu Server LTS as `UBUNTU-01` with a static IP of 10.10.10.20.
2. Create a non-root admin user with sudo and disable root SSH login.
3. Set up SSH key authentication from the Windows client and disable password login.
4. Turn on `ufw` and allow only SSH and the services you run.
5. Install a simple service (e.g. nginx) and reach it from the Windows client.
6. Practice the basics: users and groups, file permissions, `systemctl`, and reading logs with `journalctl`.

## Verification ideas

- `ssh` from Windows using a key, not a password
- `sudo ufw status verbose`
- Browser on the Windows client loading the nginx page
- `journalctl -u ssh` showing your logins

Use [`../templates/lab-template.md`](../templates/lab-template.md) when writing this up.
