# Troubleshooting & Resolutions

This document records issues encountered throughout the Hybrid Enterprise & Cloud Security Lab along with the troubleshooting process, root cause analysis, resolutions, and validation performed to restore normal operation.

---

# Windows Defender Firewall Blocking Ping

## Symptoms

- Windows systems could not ping one another.
- IP configuration appeared correct.
- Network connectivity tests produced inconsistent results.

## Cause

Inbound ICMP Echo Request traffic was blocked by Windows Defender Firewall.

## Resolution

Enable the appropriate inbound ICMP firewall rules.

## Validation

- Windows systems successfully responded to ICMP Echo Requests.
- Network connectivity between virtual machines was restored.

---

# Ubuntu Secure Boot Failure

## Symptoms

Ubuntu Server failed to boot under Hyper-V.

## Cause

The virtual machine was configured with an incompatible Secure Boot template.

## Resolution

Select the **Microsoft UEFI Certificate Authority** Secure Boot template within the Hyper-V virtual machine settings.

## Validation

- Ubuntu Server booted successfully.
- Operating system installation proceeded normally.

---

# Ubuntu Active Directory Join Failure

## Symptoms

```text
No such realm found
```

## Cause

DNS and Kerberos service discovery failed, preventing Ubuntu from locating the Active Directory domain.

## Resolution

- Verify DNS configuration.
- Verify Domain Controller accessibility.
- Verify Kerberos configuration.
- Restart SSSD after configuration changes.
- Validate Active Directory discovery using `realm`, `sssctl`, `getent`, and `id`.

## Validation

- Active Directory realm discovery succeeded.
- Ubuntu successfully joined the domain.
- Hybrid identity services became operational.

---

# Automatic Home Directory Not Created

## Symptoms

Authentication succeeded, but the user's home directory was not automatically created during first-time login.

## Cause

PAM home directory creation was not enabled.

## Resolution

Run:

```bash
sudo pam-auth-update
```

Enable:

```text
Create home directory on login
```

Restart SSSD.

## Validation

- Active Directory users successfully authenticated.
- Home directories were automatically created during first-time login.

---

# Group Policy Verification Access Denied

## Symptoms

```powershell
gpresult /scope computer /r
```

returned:

```text
Access is denied.
```

## Cause

The command requires administrative privileges.

## Resolution

Run the command using an administrative account or an elevated PowerShell session.

## Validation

- Group Policy Results successfully displayed.
- Group Policy processing was verified.

---

# Ubuntu Unable to Resolve Active Directory Users

## Symptoms

- Ubuntu successfully joined the Active Directory domain.
- Active Directory users could authenticate, but additional domain users could not be resolved.
- SSSD reported the domain as **Offline**.
- Domain Controller discovery failed despite the server being reachable.

## Cause

Two configuration issues were identified during troubleshooting:

1. Active Directory DNS required validation after the Domain Controller was unable to properly advertise LDAP SRV records.
2. Ubuntu's Netplan configuration specified the correct DNS server but did not include the required Active Directory DNS search domain (`corp.local`).

Without the DNS search domain, Ubuntu's system resolver could not properly locate Active Directory resources, preventing SSSD from discovering the Domain Controller.

## Resolution

- Validated Active Directory DNS health.
- Confirmed LDAP SRV records were present.
- Updated the Ubuntu Netplan configuration to include the `corp.local` DNS search domain.
- Applied the updated network configuration using `netplan apply`.
- Restarted SSSD.

## Validation

- SSSD reported an **Online** status.
- Active Directory Domain Controller discovery succeeded.
- Standard and administrative Active Directory users resolved successfully.
- Enterprise DNS and hybrid identity services were fully restored.

---

# Missing Sudo Policy Directory

## Symptoms

Ubuntu was configured to load modular sudo policy files from `/etc/sudoers.d`, but the directory did not exist.

## Cause

Although the modular sudo configuration was enabled within `/etc/sudoers`, the policy directory had not been created.

## Resolution

Created the directory using secure ownership and permissions.

```bash
sudo install -d -o root -g root -m 0750 /etc/sudoers.d
```

## Validation

- Verified the directory existed.
- Confirmed secure ownership and permissions.
- Successfully created enterprise sudo policy files.

---

# Active Directory Sudo Delegation

## Symptoms

The delegated Active Directory security group did not initially provide Linux administrative privileges.

## Cause

The Active Directory security group format recognized by SSSD required validation before implementing the enterprise sudo policy.

## Resolution

Validated the correct Active Directory group name using Linux identity services before creating the sudo policy.

Validated the configuration using:

```bash
sudo visudo -cf /etc/sudoers.d/ad-domain-admins
```

Corrected the policy file permissions to:

```text
0440
```

## Validation

- Enterprise sudo policy parsed successfully.
- Active Directory administrative account successfully elevated privileges using `sudo`.
- Centralized Linux administrative access was confirmed.

---

# SSH Hardening Validation

## Symptoms

The expected SSH security directives were not present within the primary `sshd_config` file.

## Cause

Ubuntu utilizes the modular `/etc/ssh/sshd_config.d` directory for additional SSH configuration rather than storing all settings within the primary configuration file.

## Resolution

Created a dedicated enterprise SSH hardening configuration within the modular configuration directory.

Validated the configuration using:

```bash
sudo sshd -t
```

Restarted the SSH service after successful validation.

## Validation

- SSH configuration validated successfully.
- SSH service restarted without errors.
- Administrative access remained operational.

---

# Host Firewall Deployment

## Symptoms

A host-based firewall had not been configured, leaving the server without inbound traffic restrictions.

## Cause

Ubuntu installs UFW but does not enable firewall protection by default.

## Resolution

- Configured the default inbound policy to **deny**.
- Configured the default outbound policy to **allow**.
- Allowed the OpenSSH application profile.
- Enabled the firewall.
- Verified the active firewall rules.

## Validation

- UFW reported an **Active** status.
- Default deny inbound policy confirmed.
- SSH administrative access remained operational.

---

# Automatic Security Updates

## Symptoms

Automatic installation of security updates had not been verified.

## Cause

The unattended-upgrades service required validation to ensure automatic security maintenance was operational.

## Resolution

- Verified the unattended-upgrades package.
- Confirmed automatic update configuration.
- Validated the unattended-upgrades service status.

## Validation

- Automatic security updates configured.
- unattended-upgrades service operational.
- Enterprise security update automation confirmed.

---

# SSSD Responder Socket Failures

## Symptoms

NSS, PAM, and PAC responder sockets reported failed states while SSSD remained active.

## Cause

Journal diagnostics identified conflicting responder activation configuration.

## Resolution

Disabled the conflicting socket units and cleared their failed states.

```bash
sudo systemctl disable --now sssd-nss.socket sssd-pam.socket sssd-pac.socket
sudo systemctl reset-failed sssd-nss.socket sssd-pam.socket sssd-pac.socket
```

## Validation

- Zero failed systemd units.
- SSSD active and domain identity resolution successful.
- Machine trust verified using `sudo adcli testjoin --domain=corp.local`.

---

# Historical Sysstat Retrieval

## Symptoms

Historical CPU queries initially displayed only the system header.

## Resolution

Explicitly collected samples into the date-based historical file using `sar -o` and retrieved them using `sar -u -f`.

## Validation

Historical CPU measurements were successfully retrieved. Scheduled collection timers remained configured.

---

# Troubleshooting Strategy

The majority of issues encountered throughout the project were resolved by validating one infrastructure layer at a time rather than rebuilding systems or repeatedly modifying configurations.

The troubleshooting methodology used throughout the project consisted of:

1. Verify network connectivity.
2. Verify DNS resolution.
3. Verify Active Directory services.
4. Verify authentication services.
5. Verify configuration files.
6. Validate service status.
7. Perform functional testing.

Following a structured troubleshooting methodology significantly reduced troubleshooting time, improved documentation quality, and increased overall infrastructure stability throughout the project.

---

# Session 7 — Monitoring and Network Validation

## Chrony synchronization

Initially unsynchronized with unresolved sources. `sudo chronyc refresh` restored five online sources, stratum 3 and normal leap status. DNS startup timing was suspected but not confirmed.

## Wazuh Linux package architecture

An arm64 DEB was rejected on the amd64 Ubuntu endpoint. Installing the matching amd64 package and enabling the service restored registration.

## Dashboard event visibility

Linux sudo events were present in manager alerts and the indexer but initially absent from the dashboard because DC01 was selected. Selecting UBUNTU01 and filtering rule 5402 exposed the event. Independent Windows event 4625 tests also succeeded.

## Private network DHCP

THREAT01 DHCP failure was expected on the private switch. Static IPv4 without gateway or DNS enabled private target connectivity. No direct enterprise or internet route was observed. Full containment is not established.

## Outstanding items

Windows evaluation expiration, Kali maintenance updates, SSSD sudo search scope warning, rootcheck rule 510 investigation, independent backups and enforced simulation containment remain follow-up items.
