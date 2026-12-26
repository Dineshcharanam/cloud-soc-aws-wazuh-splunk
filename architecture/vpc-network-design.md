# AWS VPC & Network Security Design

This document outlines the logical network segmentation, operating systems, endpoint agents, and Security Group port matrix for the Cloud SOC lab.

## Subnet Segmentation

| Subnet | Purpose | Components | Internet Exposure |
|---|---|---|---|
| **Public Subnet** | Controlled analyst entry & isolated web lab access | Bastion / Analyst access host, OWASP Juice Shop target (restricted) | Inbound restricted to `<ANALYST_PUBLIC_IP>/32` only |
| **Private Subnet** | Protected workloads & SIEM infrastructure | EC2 **Ubuntu Server**, EC2 **Windows Server**, **Wazuh Manager**, **Splunk Enterprise** | No direct inbound from `0.0.0.0/0`; outbound via NAT Gateway only for updates |

## Endpoint & Agent Setup

- **Ubuntu EC2 Instance:** Configured with SSH key-based auth (password auth disabled in hardened state; temporarily tested in isolated lab for brute-force simulation). Installed **Wazuh Agent** and **Splunk Universal Forwarder** to collect `/var/log/auth.log` and `/var/log/syslog`.
- **Windows EC2 Instance:** Installed **Wazuh Agent** and **Splunk Universal Forwarder** to ship Windows Security Event Logs (`Security`, `System`, `Application`) focusing on logon and privilege events (`4624`, `4625`, `4672`, `4720`, `4688`).

## Security Group Port Matrix

| Component | Protocol / Port | Direction | Source / Destination | Purpose |
|---|---|---|---|---|
| **Ubuntu EC2** | TCP `22` | Inbound | `<BASTION_SUBNET_CIDR>` | Restricted SSH management |
| **Windows EC2** | TCP `3389` | Inbound | `<BASTION_SUBNET_CIDR>` | Restricted RDP management |
| **Wazuh Manager** | TCP `1514` | Inbound | `<PRIVATE_SUBNET_CIDR>` | Agent-to-manager encrypted event stream |
| **Wazuh Manager** | TCP `1515` | Inbound | `<PRIVATE_SUBNET_CIDR>` | Agent enrollment / registration |
| **Wazuh Dashboard** | TCP `443` | Inbound | `<ANALYST_PUBLIC_IP>/32` | HTTPS SOC dashboard access |
| **Splunk Enterprise** | TCP `9997` | Inbound | `<PRIVATE_SUBNET_CIDR>` | Universal Forwarder log ingestion |
| **Splunk Web** | TCP `8000` | Inbound | `<ANALYST_PUBLIC_IP>/32` | Analyst search & alerting UI |
| **OWASP Juice Shop** | TCP `3000` | Inbound | `<ANALYST_PUBLIC_IP>/32` | Isolated web security lab (never expose publicly) |

## OPSEC Checklist Applied

- Avoided `0.0.0.0/0` inbound rules on SSH (`22`), RDP (`3389`), Splunk (`8000`), and Juice Shop (`3000`).
- Enabled **least-privilege IAM roles** instead of embedding static AWS access keys on EC2 instances.
- Replaced all real VPC IDs, Account IDs, and IP addresses with placeholders in public documentation.
