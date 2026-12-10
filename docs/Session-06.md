# Session 6 - Enterprise Linux Auditing & Operational Monitoring

**Date:** December 10, 2026

---

# Overview

The sixth session extended the Linux security baseline with host-level security auditing, persistent system logging, and historical performance monitoring. These capabilities support administrative accountability, incident investigation, and infrastructure troubleshooting.

---

# Objectives

- Deploy Auditd and persistent security audit rules
- Monitor privileged execution and security configuration changes
- Validate authentication and administrative event logging
- Configure log rotation and storage protection
- Establish historical performance monitoring
- Validate infrastructure health and Active Directory trust

---

# Environment Before Changes

| System | Role |
|----------|------|
| DC01 | Domain Controller |
| WIN11-01 | Domain-Joined Workstation |
| UBUNTU01 | Enterprise Linux Server |

Active Directory, DNS, Kerberos, Netlogon, and the Windows workstation secure channel were operational. Ubuntu retained domain membership and its existing SSH and firewall controls. Rsyslog, Logrotate, and Sysstat were installed; Auditd was not yet operational.

---

# Implementation

## Remote Linux Administration

Administration transitioned from the Hyper-V virtual machine console to an SSH session initiated from the Windows host. This demonstrated remote management using the existing hardened SSH service and allowed commands and validation results to be handled more efficiently.

---

## Linux Security Auditing

Auditd was installed and enabled. Persistent audit rules were loaded using `augenrules` and verified using `auditctl`.

| Monitored resources | Audit key |
|---------------------|-----------|
| /etc/passwd, /etc/group, /etc/shadow, /etc/gshadow | identity |
| /etc/sudoers, /etc/sudoers.d | privilege_config |
| /usr/lib/cargo/bin/sudo | privileged_execution |
| /etc/sssd | sssd_config |
| /etc/krb5.conf | kerberos_config |
| /etc/ssh/sshd_config, /etc/ssh/sshd_config.d | ssh_config |
| /etc/ufw | firewall_config |
| /etc/audit | audit_config |

The rules monitor writes and attribute changes to configuration resources and execution of sudo. A temporary file was created and removed within the sudo policy directory to validate configuration monitoring. Audit records identified the original login account and elevated effective identity.

---

## Authentication and Administrative Monitoring

Successful sudo execution was verified using `sudo whoami` and an interpreted audit search:

```bash
sudo ausearch -k privileged_execution -sc execve -ts recent -i
```

PAM authentication and account records were retrieved through Auditd. The system journal provided additional sudo command and session records:

```bash
sudo journalctl -t sudo --since today --no-pager -n 15
```

No USER_CMD audit records were returned during testing; administrative command evidence was instead verified through execution audit records and Journald.

---

## System Logging and Retention

Persistent Journald storage was configured with a 500 MB usage limit, 1 GB free-space target, and 30-day maximum retention. Auditd was configured independently:

| Setting | Value |
|---------|-------|
| max_log_file | 50 MB |
| num_logs | 10 |
| max_log_file_action | ROTATE |
| space_left | 1024 MB |
| space_left_action | SYSLOG |
| admin_space_left | 512 MB |
| admin_space_left_action | SUSPEND |
| disk_full_action | SUSPEND |

These settings balance investigative visibility against storage consumption. Retention is subject to log volume and storage limits; suspension protects disk capacity but interrupts audit recording. Rsyslog remained active and Logrotate was present. No external log forwarding was deployed.

---

## System Performance Monitoring

Sysstat was enabled with scheduled collection, rotation, and summary timers. Historical retention was increased to 30 days, compression retained at 10 days, and disk statistics collection enabled.

Live CPU, memory, and disk statistics were reviewed. Historical CPU data was explicitly collected and retrieved using:

```bash
sudo sar -o "/var/log/sysstat/sa$(date +%Y%m%d)" 1 2 > /dev/null
sar -u -f "/var/log/sysstat/sa$(date +%Y%m%d)"
```

The historical sample averaged 98.83% idle CPU time. Scheduled collection was configured and timers were verified; retrieval of newly scheduled samples after the retention change was not independently established.

---

# Validation

- Seven core services active: Auditd, Journald, Rsyslog, Sysstat, SSSD, SSH, and UFW
- Zero failed systemd units
- Persistent audit rule synchronization verified
- 13 active audit rules
- Zero lost audit events at final validation
- Privileged execution and configuration change events retrieved
- Successful PAM authentication and sudo journal records retrieved
- Historical performance data collection and retrieval verified
- Active Directory machine trust successfully validated

---

# Challenges Encountered

## SSSD Responder Activation

NSS, PAM, and PAC responder sockets reported failures associated with conflicting responder activation configuration. The conflicting socket units were disabled and their failed states cleared. SSSD remained active, domain identity resolution succeeded, and machine trust was validated using `adcli testjoin --domain=corp.local`.

## Sudo Executable Path

The sudo entry point resolved to `/usr/lib/cargo/bin/sudo`. The execution watch was updated to monitor the resolved executable, and successful `execve` records were subsequently retrieved.

## Historical Performance Retrieval

Initial historical queries returned only the system header. Explicit collection into the date-based Sysstat file followed by retrieval verified that historical measurements could be stored and read.

## Journal Integrity

Journald reported a truncated archived journal file and ignored it. Current sudo records remained accessible. Recovery of the affected archived file was not performed.

---

# Lessons Learned

- Audit records can preserve original login identity even when actions execute with elevated privileges.
- Security monitoring requires functional event generation and retrieval, not merely active services.
- Log retention policies must account for storage limits and the consequences of suspended auditing.
- Historical performance measurements support retrospective infrastructure troubleshooting.
- Remote SSH administration provides a practical alternative to direct virtual machine console access.

---

# Environment After Changes

| Component | Status |
|----------|:------:|
| Linux Security Auditing | ✅ Operational |
| Persistent Audit Rules | ✅ Configured |
| Privileged Activity Monitoring | ✅ Validated |
| Authentication Monitoring | ✅ Validated |
| Persistent System Logging | ✅ Configured |
| Audit Log Rotation | ✅ Configured |
| Historical Performance Monitoring | ✅ Validated |
| Active Directory Trust | ✅ Operational |
| Session 6 Implementation | ✅ Complete |

---

# Next Steps

Continue enterprise infrastructure development and extend security monitoring in subsequent sessions.

---

# Screenshots

## SSSD Responder Remediation

Verification of active SSSD, zero failed units, domain identity resolution, and machine trust.

![SSSD Responder Remediation](screenshots/session-06/sssd-remediation.png)

---

## Auditd Installation Validation

Verification of the enabled audit service and kernel auditing status.

![Auditd Installation Validation](screenshots/session-06/auditd-installation-validation.png)

---

## Enterprise Audit Rules

Verification of the persistent 13-rule audit policy.

![Enterprise Audit Rules](screenshots/session-06/enterprise-audit-rules-validation.png)

---

## Privileged Execution Audit

Successful sudo execution recorded with original user attribution.

![Privileged Execution Audit](screenshots/session-06/privileged-execution-audit.png)

---

## Privilege Configuration Audit

Audit records for controlled creation and deletion of a temporary sudo policy file.

![Privilege Configuration Audit](screenshots/session-06/privilege-configuration-audit.png)

---

## PAM Authentication Audit

Successful authentication and account validation records.

![PAM Authentication Audit](screenshots/session-06/pam-authentication-audit.png)

---

## Administrative Journal Validation

Sudo command and session evidence retrieved from Journald.

![Administrative Journal Validation](screenshots/session-06/sudo-journal-validation.png)

---

## Logging and Retention

Verification of persistent journal settings, audit rotation configuration, and active services.

![Logging and Retention](screenshots/session-06/log-retention-validation.png)

---

## Sysstat Scheduled Collection

Verification of scheduled performance collection and maintenance timers.

![Sysstat Scheduled Collection](screenshots/session-06/sysstat-timers.png)

---

## Live Performance Monitoring

CPU, memory, and storage performance measurements.

![Live Performance Monitoring](screenshots/session-06/live-performance-monitoring.png)

---

## Historical Performance Monitoring

Successful manual collection and retrieval of historical CPU measurements.

![Historical Performance Monitoring](screenshots/session-06/historical-performance-validation.png)

---

## Final Infrastructure Validation

Verification of service health, audit rules, and Active Directory trust.

![Final Infrastructure Validation](screenshots/session-06/final-health-validation.png)
