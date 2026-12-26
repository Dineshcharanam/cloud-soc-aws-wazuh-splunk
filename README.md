# Cloud SOC Monitoring & Incident Response Lab

**AWS (EC2 · IAM · VPC) · Ubuntu & Windows Endpoints · Wazuh · Splunk · Wireshark · Burp Suite · OWASP Juice Shop**

This repository documents my end-to-end **Cloud SOC Monitoring & Incident Response** lab workflow—covering cloud network design, least-privilege IAM, endpoint agent deployment on **Ubuntu** and **Windows** EC2 instances, centralized log ingestion into **Wazuh** and **Splunk**, simulated attack detection (**brute-force login attempts** and **privilege escalation**), and HTTP/network packet inspection using **Burp Suite** and **Wireshark** against **OWASP Juice Shop**.

> [!NOTE]
> **Documentation & Reference Repo:** Original lab screenshots were not retained from the live AWS session. All configs, policies, XML rules, and SPL queries in this repository are **sanitized reference artifacts** using placeholders (e.g., `<AWS_ACCOUNT_ID>`, `<EC2_PRIVATE_IP>`) to demonstrate the exact architecture, detection logic, and analyst triage workflow without exposing sensitive identifiers.

---

## Lab Architecture

```mermaid
flowchart TB
    subgraph AWS["AWS VPC (Isolated Lab Network)"]
        subgraph PUB["Public Subnet (Controlled Access)"]
            JUMP["Analyst Access / Bastion<br/>(Restricted IP Only)"]
            JUICE["OWASP Juice Shop<br/>(Controlled Web Target)"]
        end

        subgraph PRIV["Private Subnet (Endpoints & SIEM)"]
            UBU["EC2: Ubuntu Server<br/>+ Wazuh Agent<br/>+ Splunk Forwarder"]
            WIN["EC2: Windows Server<br/>+ Wazuh Agent<br/>+ Splunk Forwarder"]
            WAZ["Wazuh Manager & Dashboard<br/>(Ports 1514 / 1515 / 443)"]
            SPL["Splunk Enterprise<br/>(Ports 9997 / 8000)"]
        end
    end

    ATTACK["Simulated Attack Traffic<br/>(Brute Force / Priv Esc / Web Tests)"] --> UBU
    ATTACK --> WIN
    ATTACK --> JUICE

    UBU -->|Auth & System Logs| WAZ
    WIN -->|Windows Event Logs| WAZ
    UBU -->|Forwarded Logs| SPL
    WIN -->|Forwarded Logs| SPL
    WAZ -->|Alerts & Correlation| SPL

    JUMP -.->|Burp Suite Proxy & Wireshark| JUICE
    JUMP -.->|SOC Triage & Investigation| WAZ
    JUMP -.->|SPL Hunting & Dashboards| SPL
```

---

## What Was Tested & Analyzed

| Scenario | Target OS / App | Tools Used | Key Signal / Artifact |
|---|---|---|---|
| **Multiple Failed Logins / Brute Force** | EC2 Ubuntu (SSH) & Windows (RDP/Logon) | Wazuh, Splunk, Wireshark | Repeated auth failures (`Failed password`, Windows Event ID `4625`), burst SYN/TCP retries |
| **Privilege Escalation** | EC2 Ubuntu (`sudo`) & Windows (Admin Rights) | Wazuh, Splunk | Unexpected `sudo` / `su` execution, Windows Event ID `4672` / `4720` |
| **Web Request Forwarding & App Attacks** | OWASP Juice Shop | Burp Suite, Wireshark | Intercepted HTTP request/response forwarding, SQLi/XSS payloads, anomalous parameters |

---

## Repository Structure

```text
cloud-soc-aws-wazuh-splunk/
├── README.md                                  # Project overview & architecture diagram
├── architecture/
│   └── vpc-network-design.md                  # Subnets, Security Groups & ports table
├── configs/
│   ├── iam-least-privilege.json               # Sanitized IAM reference policy
│   └── wazuh-custom-rules.xml                 # Custom Wazuh rules (MITRE-mapped)
├── queries/
│   └── splunk-detection-queries.spl           # Splunk SPL searches & correlation logic
├── packet-analysis/
│   └── burp-wireshark-owasp-notes.md          # Packet forwarding, Wireshark filters & Burp workflow
└── incident-reports/
    └── bruteforce-and-privesc-triage.md       # L1 SOC investigation & triage playbooks
```

---

## Quick Links

- [VPC & Network Security Design](architecture/vpc-network-design.md)
- [Least-Privilege IAM Policy (Reference)](configs/iam-least-privilege.json)
- [Custom Wazuh Detection Rules (XML)](configs/wazuh-custom-rules.xml)
- [Splunk SPL Detection Queries](queries/splunk-detection-queries.spl)
- [Wireshark, Burp Suite & OWASP Juice Shop Notes](packet-analysis/burp-wireshark-owasp-notes.md)
- [Brute-Force & Privilege Escalation Triage Report](incident-reports/bruteforce-and-privesc-triage.md)

---

## Key Takeaways (L1 SOC Perspective)

- **Defense in Depth & Least Privilege:** Restricting SSH/RDP to analyst IPs and separating endpoints in private subnets shrinks the blast radius before monitoring even begins.
- **Signal Over Noise:** Raw failed logins happen constantly; combining threshold-based Wazuh rules with **Splunk correlation** (e.g., *multiple `4625` failures followed by `4624` success*) cuts false positives.
- **Cross-Layer Correlation:** Pairing **SIEM logs** (who/when/host) with **Wireshark packets** (TCP/IP flow) and **Burp Suite HTTP inspection** (exact payload & server response) turns vague alerts into high-confidence incident reports.

---

## Author

**Dinesh Charanam** — SOC Analyst | Cybersecurity Analyst  
[GitHub](https://github.com/Dineshcharanam) · [LinkedIn](https://www.linkedin.com/in/dinesh-kumar-charanam) · [charanam1o23@gmail.com](mailto:charanam1o23@gmail.com)
