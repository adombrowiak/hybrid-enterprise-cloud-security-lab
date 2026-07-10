# Session 5 - Enterprise Linux Administration & Security Hardening

**Date:** July 10, 2026

---

# Overview

The fifth session focused on strengthening the security posture of the Ubuntu Server by implementing enterprise administrative controls and system hardening. Building upon the hybrid identity integration established in previous sessions, Linux administrative privileges were centralized through Active Directory while additional security controls were implemented to reduce the server's attack surface.

Enterprise administrative access was delegated through an Active Directory security group using sudo, Secure Shell (SSH) was hardened using modular configuration files, a host-based firewall was implemented using Uncomplicated Firewall (UFW), and automatic security updates were configured to improve long-term system maintenance.

These enhancements align the Ubuntu server with common enterprise Linux administration and cybersecurity best practices while demonstrating centralized identity management across a hybrid Windows and Linux environment.

---

# Objectives

- Configure enterprise sudo administration
- Delegate Linux administrative privileges using Active Directory security groups
- Implement Secure Shell (SSH) security hardening
- Reduce unnecessary remote attack surface
- Configure a host-based firewall using UFW
- Enable automatic security updates
- Validate enterprise administrative access
- Validate host security controls

---

# Environment Before Changes

## Active Directory

- Domain: corp.local
- Active Directory Domain Services operational
- DNS operational
- Enterprise user and administrative accounts operational
- Hybrid identity integration complete

## Virtual Machines

| System | Role |
|----------|------|
| DC01 | Domain Controller |
| WIN11-01 | Domain-Joined Workstation |
| UBUNTU01 | Enterprise Linux Server |

Ubuntu Server was successfully joined to Active Directory and capable of authenticating domain users through Kerberos, LDAP, SSSD, and PAM. Administrative privileges, however, were still managed through the local Linux administrative account, while additional host security controls had not yet been implemented.

---

# Implementation

## Enterprise Sudo Administration

Administrative privileges were centralized by delegating Linux sudo access through Active Directory rather than relying solely on local administrative accounts. Ubuntu's modular sudo configuration framework was verified before creating a dedicated policy file within the /etc/sudoers.d directory.

A custom sudo policy was implemented to grant administrative privileges to the GG-DomainAdmins-Lab security group, allowing authorized Active Directory administrators to elevate privileges using sudo while maintaining centralized identity management.

Following implementation, the sudo configuration was validated using visudo before administrative access was tested using the delegated Active Directory administrative account. Successful privilege elevation confirmed that Linux administrative access was centrally managed through Active Directory rather than local Linux accounts.

---

## SSH Security Hardening

Secure Shell (SSH) was hardened to reduce the server's remote attack surface while maintaining secure administrative access. Rather than modifying the default OpenSSH configuration file, a dedicated enterprise hardening configuration was implemented using Ubuntu's modular `sshd_config.d` framework.

The enterprise configuration disabled direct root login, reduced the maximum number of authentication attempts, disabled X11 forwarding, and disabled TCP forwarding. These settings align with common enterprise Linux security baselines while preserving centralized Active Directory authentication for administrative users.

The SSH daemon configuration was validated using `sshd -t` prior to restarting the service. Following a successful validation, the SSH service was restarted and confirmed to be operating normally.

---

## Host Firewall Configuration

A host-based firewall was implemented using Uncomplicated Firewall (UFW) to provide an additional layer of network security. Prior to enabling the firewall, the OpenSSH application profile was explicitly permitted to prevent disruption of remote administrative access.

Default firewall policies were configured to deny unsolicited inbound connections while allowing outbound communications required for normal system operation. After enabling UFW, the firewall configuration was validated to confirm the active ruleset and successful implementation of the enterprise security policy.

---

## Automatic Security Updates

Automatic security updates were configured using Ubuntu's unattended-upgrades framework to improve long-term system maintenance and reduce exposure to known security vulnerabilities.

The unattended-upgrades service was verified to ensure automatic installation of security updates was enabled and operating correctly. Configuration files were reviewed to confirm the system was configured to periodically download and install applicable security updates without requiring manual administrative intervention.

This automated maintenance process supports enterprise security best practices by ensuring the operating system remains protected against newly identified vulnerabilities while reducing ongoing administrative effort.

---

# Validation

The following items were successfully validated:

- Enterprise sudo policy configured
- Active Directory administrative privilege delegation operational
- Sudo configuration successfully validated
- Active Directory administrative access verified
- SSH hardening configuration implemented
- SSH configuration successfully validated
- SSH service operational
- UFW firewall configured
- Default inbound firewall policy configured
- OpenSSH firewall rule operational
- Host firewall successfully enabled
- Automatic security updates configured
- Unattended Upgrades operational

---

---

# Challenges Encountered

## Sudo Policy Configuration

Although Ubuntu was configured to load modular sudo policies from the `/etc/sudoers.d` directory, the directory itself was not present.

The directory was manually created before implementing the enterprise administrative policy. Additional troubleshooting was required to validate the correct Active Directory security group format recognized by SSSD and to ensure the sudo policy file permissions met Ubuntu's security requirements.

---

## SSH Configuration Management

Ubuntu utilizes a modular SSH configuration framework through the `/etc/ssh/sshd_config.d` directory.

Rather than modifying the vendor-managed SSH configuration file, a dedicated enterprise hardening configuration was implemented using a separate configuration file. This approach simplifies future maintenance while reducing the risk of configuration conflicts during operating system updates.

---

## Host Firewall Deployment

Before enabling the host firewall, Secure Shell (SSH) access was explicitly permitted to prevent accidental loss of administrative connectivity.

Following firewall activation, the active rule set was verified to confirm that only the required management services remained accessible.

---

## Automatic Security Updates

The unattended-upgrades service and configuration files were reviewed to verify that automatic installation of security updates was enabled and operating correctly.

Validating both the configuration and the running service ensured the server could automatically receive applicable security updates while minimizing ongoing administrative maintenance.

---

# Lessons Learned

- Active Directory security groups provide a scalable method for centrally managing Linux administrative privileges.
- Ubuntu's modular configuration framework simplifies long-term system administration while preserving vendor-managed configuration files.
- Configuration validation using tools such as `visudo` and `sshd -t` significantly reduces the likelihood of introducing administrative errors.
- Host-based firewalls provide an additional layer of protection by limiting unnecessary inbound network access.
- Automatic security updates reduce long-term exposure to known vulnerabilities while minimizing administrative effort.
- Enterprise security hardening should be implemented incrementally with validation performed after each configuration change.

---

# Environment After Changes

| Component | Status |
|----------|:------:|
| Active Directory Sudo Delegation | ✅ Operational |
| Enterprise Sudo Policy | ✅ Configured |
| SSH Hardening | ✅ Complete |
| SSH Service | ✅ Operational |
| Host Firewall (UFW) | ✅ Operational |
| Default Inbound Firewall Policy | ✅ Configured |
| OpenSSH Firewall Rule | ✅ Operational |
| Automatic Security Updates | ✅ Configured |
| Unattended Upgrades | ✅ Operational |
| Enterprise Linux Hardening | ✅ Complete |

---

# Next Steps

Session 6 will continue enterprise Linux administration by implementing additional security monitoring, auditing, and operational management capabilities.

Planned objectives include:

- Configure Linux auditing using Auditd
- Implement centralized system logging
- Monitor authentication and administrative activity
- Configure enterprise log management
- Implement system performance monitoring
- Validate enterprise auditing and monitoring
- Document implementation and validation

---

# Screenshots

## Sudo Policy Directory

Verification that the modular sudo policy directory was created with secure ownership and permissions to support enterprise administrative policy management.

![Sudo Policy Directory](screenshots/session-05/sudoers-policy-directory.png)

---

## Sudo Configuration Validation

Validation that the enterprise sudo configuration successfully passed syntax verification using `visudo` after implementing the Active Directory administrative policy.

![Sudo Configuration Validation](screenshots/session-05/sudoers-syntax-validation.png)

---

## Active Directory Sudo Validation

Successful privilege elevation using the delegated Active Directory administrative account, demonstrating centralized Linux administrative access through the configured security group.

![Active Directory Sudo Validation](screenshots/session-05/ad-sudo-validation.png)

---

## SSH Configuration Validation

Validation that the SSH daemon configuration successfully passed syntax verification and that the SSH service remained operational following implementation of the security hardening policies.

![SSH Configuration Validation](screenshots/session-05/ssh-configuration-validation.png)
---

## Host Firewall Configuration

Verification that the Uncomplicated Firewall (UFW) was successfully configured using a default-deny inbound policy while permitting Secure Shell (SSH) administrative access.

![Host Firewall Configuration](screenshots/session-05/ufw-firewall-status.png)

---

## Automatic Update Configuration

Verification that Ubuntu was configured to automatically download and install security updates using the unattended-upgrades framework.

![Automatic Update Configuration](screenshots/session-05/automatic-update-configuration.png)

---

## Automatic Update Service

Validation that the unattended-upgrades service was enabled and operational, providing automated installation of applicable security updates.

![Automatic Update Service](screenshots/session-05/automatic-update-service.png)