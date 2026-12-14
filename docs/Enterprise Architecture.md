# Architecture

---

# Overview

The Hybrid Enterprise & Cloud Security Lab is a portfolio project designed to simulate a modern enterprise IT environment spanning Windows and Linux infrastructure integrated through centralized identity management.

The environment is being developed incrementally using industry-standard technologies and enterprise administration practices to demonstrate systems engineering, cybersecurity, hybrid identity, infrastructure automation, and future cloud integration. Each implementation phase is documented, validated, and version controlled to reflect the lifecycle of a production engineering project.

The objective is not only to deploy enterprise infrastructure, but to demonstrate the planning, implementation, troubleshooting, validation, and documentation processes expected in professional systems administration and cybersecurity engineering environments.

---

# Design Objectives

The primary objectives of this lab are to:

- Design and deploy a realistic enterprise Windows and Linux infrastructure
- Implement centralized identity management using Active Directory Domain Services (AD DS)
- Demonstrate Role-Based Access Control (RBAC) through Organizational Units, security groups, and delegated administration
- Integrate Windows and Linux systems using enterprise authentication technologies including Kerberos, LDAP, SSSD, and PAM
- Implement enterprise Linux administration and security hardening following industry best practices
- Develop practical experience with infrastructure automation using Infrastructure as Code (IaC) and configuration management
- Prepare the environment for hybrid cloud integration using Microsoft Azure and Microsoft Entra ID
- Document each implementation phase as a professional engineering project using version-controlled documentation and validation

---

# Host Environment

The lab environment is hosted on a dedicated Windows 11 workstation utilizing Microsoft Hyper-V as the virtualization platform. An external virtual switch provides network connectivity between the virtual machines and the physical network, allowing the lab to closely emulate an enterprise infrastructure.

| Component | Configuration |
|-----------|---------------|
| Host Operating System | Windows 11 |
| Hypervisor | Microsoft Hyper-V |
| Virtual Switch | Hybrid-Lab-Switch (External); Threat-Lab-Switch (Private) |

The virtualization platform provides isolated enterprise infrastructure while supporting domain services, Windows and Linux administration, hybrid identity, and future cloud integration.

---

# Virtual Machine Inventory

The lab consists of five virtual machines that collectively simulate a small enterprise environment. Each system performs a dedicated role while integrating with the overall infrastructure through centralized identity management and enterprise networking.

| System | Operating System | Primary Role |
|----------|-----------------|--------------|
| DC01 | Windows Server 2022 Desktop Experience | Active Directory Domain Controller, DNS, and Identity Services |
| WIN11-01 | Windows 11 Pro for Workstations | Domain-Joined Enterprise Workstation |
| UBUNTU01 | Ubuntu Server 26.04 LTS | Domain-Joined Enterprise Linux Server |
| SIEM01 | Ubuntu Server 24.04.5 LTS | Wazuh manager, indexer, dashboard and Filebeat |
| THREAT01 | Kali Linux Rolling | Private adversary simulation workstation |

Each virtual machine is configured to perform a specific function within the enterprise environment, allowing the lab to demonstrate Windows administration, Linux administration, hybrid identity, security engineering, and future cloud integration using a realistic multi-system architecture.

---

---

# Network Architecture

The enterprise network is organized around a centralized Active Directory domain with all systems communicating over a common Layer 3 network. Domain services, DNS resolution, authentication, and directory services are provided by the Domain Controller, allowing both Windows and Linux systems to authenticate against a single identity platform.

## Active Directory Domain

```text
corp.local
```

## Network Configuration

| System | IP Address | Primary Function |
|----------|------------|------------------|
| DC01 | 192.168.1.210 | Active Directory, DNS, Kerberos, LDAP |
| WIN11-01 | 192.168.1.220 | Domain-Joined Enterprise Workstation |
| UBUNTU01 | 192.168.1.230; 10.10.10.20 | Enterprise Linux and private target interface |
| SIEM01 | 192.168.1.240 | Centralized security monitoring |
| THREAT01 | 10.10.10.10 | Private simulation network |

### Default Gateway

```text
192.168.1.1
```

### DNS Configuration

**Primary DNS**

```text
192.168.1.210
```

**DNS Forwarders**

- Google Public DNS (8.8.8.8)
- Cloudflare DNS (1.1.1.1)

The Domain Controller provides authoritative DNS services for the `corp.local` Active Directory domain while forwarding external DNS requests to public recursive resolvers. This configuration enables reliable internal name resolution while maintaining connectivity to external resources.

---

# Current Infrastructure

The current infrastructure consists of a centralized Active Directory environment supporting Windows and Linux systems through shared identity, authentication, and directory services. The Domain Controller provides authentication, DNS, Kerberos, LDAP, and Group Policy services while the Windows workstation and Ubuntu server consume these enterprise services through centralized identity management.

```text
                            Windows 11 Host
                                   │
                          Microsoft Hyper-V
                                   │
                    Hybrid-Lab-Switch (External)
                                   │
        ┌──────────────────────────┼──────────────────────────┐
        │                          │                          │
        ▼                          ▼                          ▼

      DC01                     WIN11-01                 UBUNTU01

 Windows Server 2022          Windows 11              Ubuntu Server
 Domain Controller            Enterprise              Enterprise Linux
                              Workstation             Server

 • Active Directory           • Domain Joined         • Domain Joined
 • DNS                        • Kerberos             • Kerberos
 • Kerberos                   • Group Policy         • LDAP
 • LDAP                                              • SSSD
 • Group Policy                                      • PAM
 • Organizational Units                              • Enterprise DNS
 • Security Groups                                   • AD Sudo Delegation
                                                     • SSH Hardening
                                                     • UFW Firewall
                                                     • Automatic Security Updates
```

The current architecture demonstrates a hybrid enterprise environment where Windows and Linux systems authenticate against a common Active Directory identity platform while maintaining operating system-specific administration and security controls.

---

# Active Directory Architecture

Active Directory Domain Services (AD DS) serves as the centralized identity platform for the enterprise environment. The domain provides authentication, authorization, directory services, DNS integration, and policy management for both Windows and Linux systems.

## Organizational Unit Structure

```text
corp.local
│
├── Admin
├── Computers
├── Groups
├── Servers
├── Service Accounts
├── Users
└── Workstations
```

The Organizational Unit (OU) hierarchy separates directory objects by administrative function, simplifying resource management while supporting delegated administration and targeted Group Policy deployment.

Administrative accounts, standard users, computers, servers, service accounts, and security groups are organized into dedicated containers to improve scalability, simplify administration, and support future infrastructure expansion.

The current Active Directory implementation provides:

- Centralized authentication
- Centralized authorization
- Organizational Unit management
- Enterprise DNS
- Group Policy administration
- Security group management
- Hybrid Windows and Linux identity services

---

# Enterprise Identity Architecture

Enterprise identity is centrally managed through Active Directory, providing a unified authentication platform for both Windows and Linux systems.

Windows systems authenticate natively through Active Directory, while Ubuntu Server integrates using enterprise identity services including Kerberos, LDAP, SSSD, PAM, `realmd`, and `adcli`. This hybrid identity model allows both operating systems to authenticate against the same directory while maintaining their native administration models.

## Identity Services

- Active Directory Domain Services (AD DS)
- Enterprise DNS
- Kerberos
- LDAP
- SSSD
- PAM
- realmd
- adcli

Windows and Linux systems authenticate against the same centralized identity platform while supporting secure authentication, delegated administration, and enterprise access control.

---

# Security Architecture

The lab implements a layered security architecture designed to reflect common enterprise infrastructure deployments. Security controls are applied across identity management, operating system administration, network access, and automated system maintenance to reduce the overall attack surface while maintaining centralized administrative control.

## Identity Security

Identity and access management is centralized through Active Directory Domain Services (AD DS), providing authentication and authorization for both Windows and Linux systems.

Current identity controls include:

- Active Directory Domain Services (AD DS)
- Role-Based Access Control (RBAC)
- Enterprise Security Groups
- Least Privilege Administration
- Dedicated Administrative Accounts
- Kerberos Authentication
- LDAP Directory Services

## Windows Security

Windows systems are centrally managed using Group Policy to provide consistent configuration and administrative control throughout the domain.

Current Windows security controls include:

- Organizational Unit Management
- Group Policy Objects (GPOs)
- Enterprise DNS
- Centralized Authentication
- Security Group Administration

## Linux Security

Ubuntu Server has been hardened using enterprise Linux administration and security best practices while maintaining centralized identity through Active Directory.

Current Linux security controls include:

- Active Directory Sudo Delegation
- SSH Hardening
- Host Firewall (UFW)
- Automatic Security Updates
- SSSD
- PAM
- Least Privilege Administration

## Linux Auditing & Operational Monitoring

- Auditd with 13 active rules for privileged execution and security configuration monitoring
- Persistent Journald storage and independent Auditd rotation
- Rsyslog and Logrotate for local log management
- Sysstat historical performance monitoring with 30-day configured retention
- SSH-based remote administration from the Windows host

Local logging remains in place; Wazuh agents now forward selected security telemetry to SIEM01.

This layered approach provides centralized identity management while implementing operating system-specific security controls appropriate for both Windows and Linux environments.

---

# Technology Stack

The current lab environment utilizes a combination of Microsoft and open-source technologies to simulate a modern hybrid enterprise infrastructure.

## Virtualization

- Microsoft Hyper-V

## Identity & Directory Services

- Active Directory Domain Services (AD DS)
- Enterprise DNS
- Kerberos
- LDAP
- SSSD
- PAM
- realmd
- adcli

## Windows Infrastructure

- Windows Server 2022
- Windows 11 Pro for Workstations
- Group Policy
- Organizational Units
- Security Groups

## Linux Infrastructure

- Ubuntu Server 26.04 LTS
- OpenSSH
- Netplan
- systemd-resolved
- sudo
- unattended-upgrades

## Security

- Role-Based Access Control (RBAC)
- Least Privilege Administration
- Active Directory Sudo Delegation
- SSH Hardening
- UFW Host Firewall
- Automatic Security Updates

## Networking

- Hyper-V External Virtual Switch
- IPv4 Static Addressing
- Enterprise DNS
- DNS Forwarders

---

# Future Architecture

The current environment establishes the foundation for future enterprise infrastructure expansion. As the project progresses, additional technologies will be integrated to demonstrate infrastructure automation, hybrid cloud services, containerization, and security operations.

## Infrastructure Automation

- OpenTofu
- Ansible

Infrastructure provisioning and configuration management will be automated to improve consistency, scalability, and repeatability while reducing manual administrative effort.

## Containerization

- Docker

Containerized workloads will be introduced to demonstrate modern application deployment, service isolation, and infrastructure portability.

## Cloud Integration

- Microsoft Entra ID
- Azure CLI
- Azure Virtual Network
- Azure Virtual Machines
- Azure Key Vault

Hybrid cloud services will extend the on-premises Active Directory environment into Microsoft Azure, demonstrating identity synchronization, cloud resource administration, and hybrid infrastructure management.

## Security Operations

- Microsoft Defender
- Microsoft Sentinel
- Windows Event Forwarding (WEF)
- Sysmon

Additional security monitoring capabilities will provide centralized event collection, endpoint visibility, security analytics, and incident investigation to simulate a modern enterprise Security Operations Center (SOC) environment.

---

# Authentication Architecture

Authentication within the lab is centralized through Active Directory Domain Services (AD DS), providing a common identity platform for both Windows and Linux systems.

Windows systems authenticate natively using Kerberos and receive centralized policy management through Group Policy, while Ubuntu Server integrates with Active Directory using Kerberos, LDAP, SSSD, and PAM. This architecture enables a consistent authentication experience across both operating systems while maintaining platform-specific administration.

```text
                        Active Directory
                   Domain Services (AD DS)
                              │
         ┌────────────────────┼────────────────────┐
         │                    │                    │
         ▼                    ▼                    ▼
       DNS               Kerberos               LDAP
         │                    │                    │
         └────────────────────┼────────────────────┘
                              │
          ┌───────────────────┴───────────────────┐
          │                                       │
          ▼                                       ▼

    WIN11-01                               UBUNTU01
 Enterprise Workstation             Enterprise Linux Server
          │                                       │
          │                               Kerberos Authentication
          │                               LDAP Directory Services
          │                               SSSD Identity Services
          │                               PAM Authentication
          │                               AD Sudo Delegation
          │
          ▼
   Group Policy
```

Windows and Linux systems authenticate against the same centralized identity platform while maintaining operating system-specific management and security controls. This architecture provides centralized authentication, authorization, and administrative consistency throughout the environment.

---

---

# Current Project Status

The Hybrid Enterprise & Cloud Security Lab has progressed from a standalone virtual infrastructure to a fully operational hybrid enterprise environment supporting centralized identity management, Windows and Linux administration, and enterprise security controls.

| Component | Status |
|-----------|:------:|
| Hyper-V Infrastructure | ✅ Complete |
| Active Directory Domain Services | ✅ Operational |
| Enterprise DNS | ✅ Operational |
| Windows Domain Integration | ✅ Complete |
| Linux Domain Integration | ✅ Complete |
| Hybrid Identity | ✅ Operational |
| Role-Based Access Control (RBAC) | ✅ Complete |
| Organizational Unit Structure | ✅ Complete |
| Group Policy | ✅ Complete |
| Active Directory Sudo Delegation | ✅ Complete |
| SSH Hardening | ✅ Complete |
| Host Firewall (UFW) | ✅ Complete |
| Automatic Security Updates | ✅ Complete |
| Linux Security Auditing | ✅ Complete |
| Persistent Logging & Retention | ✅ Complete |
| Historical Performance Monitoring | ✅ Complete |
| Infrastructure Automation | 🚧 Planned |
| Hybrid Cloud Integration | 🚧 Planned |
| Containerization | 🚧 Planned |
| Centralized SIEM | ✅ Operational |
| Private simulation infrastructure | ✅ Complete |
| Security Operations | 🚧 Operational exercises next |

The current environment provides a stable enterprise foundation for future implementation of infrastructure automation, hybrid cloud services, containerization, and advanced security monitoring while continuing to follow enterprise architecture and documentation best practices.

# Session 7 topology

```text
Hybrid-Lab-Switch (External, 192.168.1.0/24)
  DC01 .210 | WIN11-01 .220 | UBUNTU01 eth0 .230 | SIEM01 .240
       Wazuh endpoint agents ---------------------> SIEM01

Threat-Lab-Switch (Private, 10.10.10.0/24)
  THREAT01 .10 <------> UBUNTU01 eth1 .20
```

THREAT01 has no default route or DNS; Ubuntu forwarding is disabled. Direct connectivity tests passed for the private target and failed for enterprise/internet destinations. This does not guarantee containment after target compromise. Disconnect the target external NIC or independently enforce isolation before active simulations. Five VM recovery checkpoints were verified; independent backups remain necessary. See [Session 7](Session-07.md).
