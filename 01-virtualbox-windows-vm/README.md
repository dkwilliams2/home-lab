# Lab 01: Windows 11 VM in VirtualBox

Set up Oracle VirtualBox and installed Windows 11 as a guest VM. This VM becomes the domain client in later labs.

## Goal

- Enable hardware-assisted virtualization on the host
- Install VirtualBox and create a Windows 11 VM from an ISO
- Confirm the VM has Internet access

## Setup

| VM | OS | vCPU | RAM | Disk | Network adapter |
|----|----|------|-----|------|-----------------|
| Windows11-64bit | Windows 11 (64-bit) | TODO | 4 GB (4096 MB) | TODO GB | NAT |

## Steps

1. Confirmed hardware-assisted virtualization (Intel VT-x / AMD-V) was enabled in UEFI/BIOS, then restarted Windows.
2. Installed Oracle VirtualBox with the default settings.
3. Created a new VM named `Windows11-64bit` and selected the Windows 11 ISO.
4. Confirmed the Windows edition matched the ISO, and set the guest username and password.
5. Recorded the VM hardware settings (memory and virtual disk size).
6. Booted from the ISO and completed the Windows installation.
7. Opened Microsoft Edge in the VM to confirm Internet access.
8. Shut down the VM, opened **Settings → Storage**, and removed the "Unattended" image attachment.

## Verification

| Check | Command / action | Result |
|-------|------------------|--------|
| Virtualization enabled on host | Task Manager → Performance → CPU → "Virtualization" | TODO |
| VM boots to Windows 11 | Start VM | TODO |
| Internet access | Open a website in Edge | TODO |
| Network settings | `ipconfig /all` in the VM | TODO (NAT gives a 10.0.2.x address) |

Screenshots: [`screenshots/`](screenshots/)

## Troubleshooting

1. TODO

## Takeaways

- Hardware virtualization has to be enabled in firmware before VirtualBox can run 64-bit guests well.
- Windows 11 needs TPM 2.0 and Secure Boot, so the VM must use EFI with a virtual TPM.
- The "Unattended" image is a temporary install disk; removing it after setup keeps the VM's storage clean.
- TODO: anything else you noticed
