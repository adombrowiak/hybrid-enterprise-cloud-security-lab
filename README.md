# Hybrid Enterprise & Cloud Security Lab

![Status](https://img.shields.io/badge/Status-Active%20Development-blue)
![Windows Server](https://img.shields.io/badge/Windows_Server-2022-0078D6)
![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04-E95420)
![Hyper-V](https://img.shields.io/badge/Hyper--V-Lab-5C2D91)
![License](https://img.shields.io/badge/License-MIT-green)

---

## Overview

The Hybrid Enterprise & Cloud Security Lab is a portfolio project designed to simulate a modern enterprise IT environment spanning Windows and Linux infrastructure. The project focuses on implementing enterprise identity management, systems administration, infrastructure automation, and cloud technologies while documenting every phase as if it were a production engineering project.

The objective is to gain practical experience designing, deploying, securing, and managing hybrid infrastructure using industry-standard tools and best practices.

---

## Project Goals

- Design an enterprise Active Directory environment
- Implement Role-Based Access Control (RBAC)
- Centralize authentication across Windows and Linux
- Deploy and manage enterprise infrastructure
- Automate infrastructure using Infrastructure as Code (IaC)
- Integrate Microsoft Azure services
- Build a professional cybersecurity and systems engineering portfolio

---

## Current Environment

### Virtualization

- Hyper-V

### Operating Systems

- Windows Server 2022 Desktop Experience
- Windows 11 Pro for Workstations
- Ubuntu Server 26.04 LTS
- Ubuntu Server 24.04.5 LTS (SIEM01)
- Kali Linux Rolling (THREAT01)

### Identity & Directory Services

- Active Directory Domain Services (AD DS)
- Active Directory Organizational Units (OU)
- Enterprise Role-Based Access Control (RBAC)
- Kerberos
- LDAP
- SSSD
- PAM

### Networking

- DNS
- DNS Forwarders
- Hyper-V External Virtual Switch
- Hyper-V Private Threat-Lab-Switch

### Security

- Group Policy
- Enterprise Security Groups
- Least Privilege Administration

### Linux Services

- OpenSSH
- SSSD
- UFW
- unattended-upgrades
- Auditd
- Journald
- Rsyslog
- Logrotate
- Sysstat
- Git
- curl
- wget
- htop
- tree
- unzip

---

## Lab Architecture

Architecture diagrams and infrastructure documentation are maintained within the `docs` and `diagrams` directories.

Current architecture includes:

- Hyper-V virtualization
- Windows Server Active Directory domain
- Windows 11 domain-joined workstation
- Enterprise Linux server integrated with Active Directory
- Enterprise DNS and Kerberos authentication
- Centralized identity management across Windows and Linux
- Active Directory delegated Linux administration
- Host-based firewall protection
- Enterprise SSH hardening

---

## Technologies Planned

### Infrastructure

- Docker
- OpenTofu
- Ansible

### Cloud

- Microsoft Entra ID
- Azure CLI
- Azure Virtual Networks
- Azure Virtual Machines
- Azure Key Vault
- Azure Monitor

### Security

- Group Policy
- Enterprise Security Groups
- Least Privilege Administration
- Active Directory Sudo Delegation
- SSH Hardening
- UFW Host Firewall
- Automatic Security Updates

---

## Skills Demonstrated

- Windows Server Administration
- Linux Administration
- Active Directory
- DNS Administration
- Group Policy Management
- Kerberos Authentication
- LDAP
- Hybrid Identity
- Role-Based Access Control (RBAC)
- Enterprise Linux Hardening
- SSH Administration
- Host Firewall Administration
- Enterprise Troubleshooting
- Infrastructure Documentation
- Security Hardening

---

## Current Status

**Status:** 🚧 Active Development

### Completed

- ✅ Hyper-V virtual infrastructure
- ✅ Windows Server 2022 deployment
- ✅ Active Directory Domain Services (AD DS)
- ✅ Enterprise DNS configuration
- ✅ Windows 11 domain join
- ✅ Enterprise Organizational Unit (OU) hierarchy
- ✅ Standard and administrative user accounts
- ✅ Role-Based Access Control (RBAC)
- ✅ Security group implementation
- ✅ Baseline Group Policy deployment
- ✅ Ubuntu Server integration with Active Directory
- ✅ Kerberos authentication
- ✅ LDAP integration
- ✅ SSSD configuration
- ✅ Automatic home directory provisioning via PAM
- ✅ Active Directory sudo delegation
- ✅ Enterprise SSH hardening
- ✅ UFW host firewall deployment
- ✅ Automatic security updates
- ✅ Linux security auditing and privileged activity monitoring
- ✅ Persistent system logging and audit log rotation
- ✅ Historical system performance monitoring

- ✅ Wazuh centralized monitoring and three endpoint agents
- ✅ Windows and Linux security event validation
- ✅ Private threat simulation infrastructure and five VM baseline checkpoints

### In Progress

- 🚧 Practical security investigations and operational engineering

### Planned

- 📋 Infrastructure as Code
- 📋 Configuration Management
- 📋 Docker
- 📋 Entra ID
- 📋 Azure
- 📋 Sentinel
- 📋 Cloud Security Automation

---

## Project Documentation

| Session | Focus Area | Status | Documentation |
|----------|------------|:------:|---------------|
| Session 1 | Initial Infrastructure Deployment | ✅ Complete | [Session-01](docs/Session-01.md) |
| Session 2 | Active Directory & Domain Services | ✅ Complete | [Session-02](docs/Session-02.md) |
| Session 3 | Enterprise Identity & Hybrid Linux Integration | ✅ Complete | [Session-03](docs/Session-03.md) |
| Session 4 | Hybrid Identity Validation & Enterprise Linux Integration | ✅ Complete | [Session-04](docs/Session-04.md) |
| Session 5 | Enterprise Linux Administration & Security Hardening | ✅ Complete | [Session-05](docs/Session-05.md) |
| Session 6 | Enterprise Linux Auditing & Operational Monitoring | ✅ Complete | [Session-06](docs/Session-06.md) |
| Session 7 | Enterprise Security Monitoring & Adversary Simulation Infrastructure | ✅ Complete | [Session-07](docs/Session-07.md) |

---

## Project Roadmap

| Milestone | Status |
|------------|:------:|
| Enterprise Active Directory | ✅ |
| Windows Domain Services | ✅ |
| Hybrid Linux Integration | ✅ |
| Enterprise Linux Administration | ✅ |
| Enterprise Linux Security Hardening | ✅ |
| Infrastructure as Code | 📋 |
| Container Platform | 📋 |
| Azure Integration | 📋 |
| Linux Security Auditing & Operational Monitoring | ✅ |
| Centralized Security Monitoring | ✅ |
| SIEM Integration | ✅ |
| Detection Engineering | 📋 |

---

## Repository Structure

```text
hybrid-enterprise-cloud-security-lab/
│
├── README.md
├── build-log.md
│
├── docs/
│   ├── Session-01.md
│   ├── Session-02.md
│   ├── Session-03.md
│   ├── Session-04.md
│   ├── Session-05.md
│   ├── Session-06.md
│   ├── Session-07.md
│   ├── Enterprise Architecture.md
│   ├── Build-Log.md
│   ├── Lessons-Learned.md
│   ├── Troubleshooting.md
│   └── screenshots/
│
├── diagrams/
│
└── scripts/
    ├── linux/
    └── powershell/
```

---

## License

This project is intended for educational and portfolio purposes.

## Operational phase

The initial infrastructure build is complete. Future work focuses on practical investigations, engineering and troubleshooting. Active adversary simulations require independently enforced containment; the dual-homed Ubuntu target is not a sufficient isolation boundary. Cloud and automation are future extensions.
