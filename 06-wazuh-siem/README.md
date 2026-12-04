# Lab 06: Wazuh SIEM Deployment and Brute-Force Detection

Stand up a Wazuh manager, enroll a Linux and a Windows endpoint as agents, then generate failed SSH logins and trace the alert back to the endpoint that logged it. This is the core loop of SOC work: collect logs, raise an alert, investigate it.

> Built in a hosted virtual lab environment, not on my VirtualBox host, so the addressing (192.168.10.0/24) differs from the target lab network in the main README.

## Goal

- Run the Wazuh dashboard on the manager and reach it from another machine
- Enroll a Linux agent and a Windows agent and confirm both report as **Active**
- Generate failed SSH logins and find the resulting alert with Threat Hunting

## Setup

| VM | Role | OS | IP |
|----|------|----|----|
| kali | Wazuh manager + dashboard | Kali Linux | 192.168.10.25 |
| Linux01 | Agent 001 | Ubuntu 26.04 LTS | 192.168.10.26 |
| WinSecVM | Agent 002, analyst workstation | Windows 11 Enterprise | 192.168.10.100 |

Wazuh **4.14.7** on the manager and both agents. Dashboard on port 8088, agent traffic on 1514/tcp.

```
          +--------------------------+
          |  kali (Wazuh manager)    |
          |  192.168.10.25           |
          |  dashboard :8088         |
          |  agent comms :1514/tcp   |
          +------------+-------------+
                       |
         +-------------+-------------+
         |                           |
 +-------+--------+         +--------+--------+
 | Linux01 (001)  |         | WinSecVM (002)  |
 | 192.168.10.26  |         | 192.168.10.100  |
 +----------------+         +-----------------+
```

## Steps

### 1. Start the dashboard

Configured the dashboard to listen on all interfaces on port 8088 (no TLS in this lab), then restarted and checked it.

```bash
systemctl restart wazuh-dashboard
systemctl status wazuh-dashboard
```

![Dashboard service running](screenshots/01-kali-dashboard-status.jpg)

### 2. Find the manager's address

Agents need the manager's routable address, not `localhost`.

```bash
ip -4 -o addr show
```

| Interface | Address | Used? |
|-----------|---------|-------|
| lo | 127.0.0.1 | No, loopback |
| **eth0** | **192.168.10.25** | **Yes, lab network** |
| eth1 | 172.20.193.12 | No, platform DHCP adapter |
| docker0 | 172.17.0.1 | No, Docker bridge |

Before enrollment, `agent_control -l` listed only the manager:

![Manager IP and empty agent list](screenshots/02-manager-ip-and-agent-list.jpg)

### 3. Enroll the Linux agent (Linux01)

Generated the command in **Endpoints → Deploy new agent** (Linux, DEB amd64, server 192.168.10.25), then ran it on Linux01:

```bash
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.14.7-1_amd64.deb \
  && sudo WAZUH_MANAGER='192.168.10.25' dpkg -i ./wazuh-agent_4.14.7-1_amd64.deb

systemctl daemon-reload
systemctl enable wazuh-agent
systemctl start wazuh-agent
```

![Linux agent running](screenshots/03-linux01-agent-running.jpg)

![Dashboard overview with the first active agent](screenshots/04-dashboard-overview.jpg)

### 4. Enroll the Windows agent (WinSecVM)

From an elevated PowerShell session:

```powershell
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.7-1.msi -OutFile $env:tmp\wazuh-agent
msiexec.exe /i $env:tmp\wazuh-agent /q WAZUH_MANAGER='192.168.10.25'

Start-Service -Name WazuhSvc
Get-Service  -Name WazuhSvc
```

![Windows agent running](screenshots/05-windows-agent-running.jpg)

### 5. Generate and hunt a failed login

From Kali, tried to SSH into Linux01 with wrong passwords until the connection was refused:

```bash
ssh labuser@192.168.10.26
# Permission denied, please try again.  (x3)
# labuser@192.168.10.26: Permission denied (publickey,password).
```

Then in **Threat intelligence → Threat Hunting** I filtered on:

```
rule.groups:authentication_failed
```

The failed-login alerts showed **agent.name = Linux01**. The machine that *receives* the login attempt is the one that logs it and raises the alert. The attacking host (kali) and the analyst workstation (WinSecVM) don't. The MITRE ATT&CK panel mapped the activity to Valid Accounts, Remote Services / SSH, Password Guessing and Brute Force.

![Threat Hunting, authentication failures](screenshots/07-threat-hunting-auth-failures.jpg)

## Verification

| Check | Command / action | Result |
|-------|------------------|--------|
| Dashboard running | `systemctl status wazuh-dashboard` | active (running) |
| Linux agent running | `systemctl status wazuh-agent` | active (running) |
| Linux agent points at manager | `grep -A2 "<server>" /var/ossec/etc/ossec.conf` | `<address>192.168.10.25</address>`, port 1514 |
| Linux agent connected | `grep -i "connected to the server" /var/ossec/logs/ossec.log` | `Connected to the server ([192.168.10.25]:1514/tcp)` |
| Windows agent running | `Get-Service -Name WazuhSvc` | Running |
| Both agents enrolled | `/var/ossec/bin/agent_control -l` on the manager | 001 Linux01 Active, 002 WinSecVM Active |
| Dashboard agent count | Endpoints → Agents summary | Active (2), Disconnected (0) |
| Failed login detected | Threat Hunting, `rule.groups:authentication_failed` | Alerts from agent Linux01 |

![Two active agents](screenshots/06-endpoints-two-active-agents.jpg)

## Troubleshooting

1. **Problem:** The lab checks said the agent install never ran on Linux01. **Cause:** I ran the install in the manager's (kali) terminal by mistake. **Fix:** Switched to the Linux01 VM and ran it there.
2. **Problem:** `Unit wazuh-agent4.service could not be found`. **Cause:** Typo. **Fix:** `systemctl status wazuh-agent`.
3. **Problem:** The dashboard's **Copy command** button copied nothing, so the paste into PowerShell was empty. **Cause:** Most likely the browser blocking clipboard access on a plain-HTTP page. **Fix:** Selected the command text by hand and copied it with Ctrl+C.
4. **Problem:** `Start-Service: Cannot find any service with service name 'WazuhSvc'`. **Cause:** The agent wasn't installed yet, because of problem 3, and `msiexec /q` returns right away while it installs in the background. **Fix:** Ran the install, waited about 30 seconds, then started the service.
5. **Problem:** The lab rejected my answer for which agent raised the alert. **Cause:** I pasted the search query into the answer box instead of the agent name. **Fix:** Entered `Linux01`.

## Takeaways

- Agents must point at the manager's routable IP. `localhost` only works on the manager itself.
- In a multi-VM lab, check which machine a terminal belongs to before running an install.
- Verify in layers: service running, then the agent log shows "Connected to the server", then the dashboard shows Active.
- An alert's `agent.name` is the endpoint that logged the event, which is usually the *target* of the attack, not its source.
- Next: add an active-response rule that blocks an IP after repeated SSH failures, and turn on File Integrity Monitoring for Linux01.
