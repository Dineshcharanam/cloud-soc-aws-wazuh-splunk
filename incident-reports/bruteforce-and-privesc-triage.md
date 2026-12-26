# Simulated Incident Investigation & Triage Playbook

This document captures the structured **L1 SOC triage workflow** practiced during the Cloud SOC lab for two core alert scenarios: **Brute-Force / Multiple Login Attempts** and **Privilege Escalation**.

---

## Scenario 1: Multiple Failed Login Attempts (Brute Force)

- **MITRE ATT&CK:** `T1110` — Brute Force (`T1110.001` Password Guessing)
- **Targets Tested:** EC2 **Ubuntu** (SSH) & EC2 **Windows** (Logon)
- **Detection Source:** Wazuh Rules `100101` / `100102` + Splunk SPL Query #1 & #2
- **Initial Severity:** Medium → Escalate to **High** if followed by a successful login (`4624` / `Accepted password`)

### L1 Investigation Steps
1. **Validate the Alert:** Confirm alert timestamp, destination host (`Ubuntu` / `Windows`), source IP, targeted username(s), and failure count.
2. **Check Correlation (Did the Attacker Get In?):** Run Splunk Query #2 (`EventCode=4625` followed by `EventCode=4624`) or search Ubuntu auth logs for `Accepted password` / `Accepted publickey` from the same `<SRC_IP>`.
3. **Correlate Network Layer:** Check **Wireshark** / VPC flow data for repeated `tcp.port == 22` or `3389` connection attempts and verify whether the source IP is internal/authorized or external/suspicious.
4. **Determine Verdict:**
   - **False Positive:** Known analyst/admin mistyping credentials from an approved IP, zero post-login anomaly.
   - **True Positive:** Sustained automated attempts across invalid/privileged accounts, non-whitelisted source IP, or successful login after repeated failures.
5. **Containment & Remediation:**
   - Block malicious `<SRC_IP>` at the AWS Security Group / host firewall (`ufw` / Windows Firewall / `fail2ban`).
   - Disable SSH password login in favor of key-based authentication; enforce MFA and account lockout policies.
   - If compromised: rotate credentials, isolate the EC2 instance in a quarantine Security Group, and escalate to **L2 Incident Response** with full log timestamps.

---

## Scenario 2: Privilege Escalation Attempt

- **MITRE ATT&CK:** `T1548.003` (Abuse Elevation Control: Sudo) · `T1136.001` / `T1098` (Account Creation / Privileged Group Modification)
- **Targets Tested:** EC2 **Ubuntu** (`sudo`) & EC2 **Windows** (`4672`, `4720`, `4732`)
- **Detection Source:** Wazuh Rules `100103` / `100104` + Splunk SPL Query #3 & #4
- **Initial Severity:** **High**

### L1 Investigation Steps
1. **Identify Who & What:** Pull the exact user (`SubjectUserName` / Linux user), process/command executed (`COMMAND=` / Event ID `4688`), timestamp, and originating session IP.
2. **Verify Authorization:** Check whether a scheduled change ticket, maintenance window, or known admin task explains the elevated command or account addition.
3. **Check Surrounding Context (15 min before & after):**
   - Were there failed logins right before the escalation?
   - Were new SSH keys added (`~/.ssh/authorized_keys`), suspicious services created (`7045`), or new local admins added (`4732`)?
4. **Determine Verdict:**
   - **True Positive (Suspicious):** Non-admin account attempting `sudo` on sensitive paths (`/etc/shadow`, `/etc/sudoers`), creating an unauthorized local account, or modifying privileged groups outside approved windows.
5. **Containment & Remediation:**
   - Escalate immediately to **L2** with timeline, host details, account names, and raw event excerpts.
   - Suspend/disable unauthorized accounts, revoke temporary credentials/keys, and apply **least-privilege** IAM & sudoers policies.

---

## Standard Escalation Ticket Summary Format

```text
Ticket Title: [High/Medium] <Attack Type> on <Host OS> (<Hostname>)
Detection Time (UTC): <YYYY-MM-DD HH:MM:SS>
Source IP / User: <SRC_IP> / <USERNAME>
SIEM / Rule ID: Wazuh Rule <ID> | Splunk Query <Name>
Key Evidence: <Count of failures, success event Y/N, command or Event IDs>
Verdict: True Positive / False Positive (Needs Verification)
Immediate Action Taken: <Blocked IP / Notified L2 / Monitored>
Recommended Next Step: <Credential reset / Quarantine / Sudoers audit>
```
