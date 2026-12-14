# Session 7 — Enterprise Security Monitoring & Adversary Simulation Infrastructure

**Date:** December 14, 2026  
**Status:** Infrastructure implementation complete; active attack exercises deferred pending containment.

## Objectives
Deploy centralized endpoint monitoring, validate representative Windows and Linux security events, establish a private adversary simulation network, and create recovery checkpoints for all five VMs.

## Enterprise readiness and host resources
The existing domain is `corp.local`. UBUNTU01 had 13 audit rules, active auditd, rsyslog and SSSD, zero failed units, and a successful `adcli testjoin`. Host diagnostics identified HDD saturation (100% active time, approximately 155 ms latency) while CPU utilization was low. NVMe storage was selected for active VM workloads; UBUNTU01 settings subsequently showed its smart paging path on E:. Exact migration inventory should be confirmed separately rather than inferred.

Chrony initially reported unsynchronized time and unresolved sources. `sudo chronyc refresh` restored five online sources, stratum 3 and normal leap status. DNS startup timing was a possible cause, not established. DC01 reported successful synchronization and approximately 0.12–0.17 second stripchart offsets.

## SIEM01 deployment
Ubuntu Server 24.04.5 LTS, 4 vCPU, 8 GB RAM, 100 GB virtual disk, static IPv4 192.168.1.240/24. LVM root expanded to approximately 97 GiB before filesystem overhead. OpenSSH enabled. Wazuh all-in-one deployment provided manager, indexer, dashboard and Filebeat; all four services were active. Dashboard accessed over HTTPS; browser trust warning remained. Credentials are not recorded.

| Endpoint | Agent ID | Address | Status during validation |
|---|---|---|---|
| DC01 | 001 | 192.168.1.210 | Active |
| WIN11-01 | 002 | 192.168.1.220 | Active |
| UBUNTU01 | 003 | 192.168.1.230 | Active |

Windows agents installed using the Wazuh MSI; Ubuntu used the amd64 DEB after an arm64 package was rejected. Agent version 4.14.11. All three registered successfully.

## Event pipeline validation
- UBUNTU01: `sudo whoami` generated rule 5402 (successful sudo, level 3); verified manager JSON, Filebeat connectivity, indexer count and dashboard event.
- WIN11-01: controlled incorrect password generated Windows event 4625, Wazuh rule 60122, level 5.
- DC01: separate controlled incorrect password generated event 4625, rule 60122, level 5. Cross-machine domain authentication correlation was not established.
- Indexer returned 51 UBUNTU01 documents with three successful shards and zero failed shards at measurement time.
- Final SIEM health: four services active, three remote agents active, zero failed systemd units, 4.9 GiB available RAM, 58 GiB available root storage (36% used).

## THREAT01 deployment
Kali GNU/Linux Rolling, kernel 6.18.12+kali-amd64, Xfce, Generation 2 Hyper-V VM, Secure Boot disabled, 4 vCPU, 4 GB configured RAM, 80 GB virtual disk. Root filesystem 74 GiB, 55 GiB available; zero failed units. Local account separate from AD. Installed tool paths verified for Nmap, Wireshark, Metasploit and Burp Suite; tools were not executed.

## Network architecture and configuration
`Hybrid-Lab-Switch` remains External (192.168.1.0/24); `Threat-Lab-Switch` is Private (10.10.10.0/24). THREAT01 is attached only to the private switch, with static 10.10.10.10/24 and no IPv4 gateway or DNS. A link-local IPv6 address remained visible. Installer DHCP failure was expected; persistent IPv4 configuration was completed through NetworkManager GUI because console clipboard typing did not work.

UBUNTU01 retains eth0 (192.168.1.230/24, gateway 192.168.1.1, DNS 192.168.1.210) and adds eth1 (10.10.10.20/24). A separate `/etc/netplan/01-threat-lab.yaml` was created with permissions 0600:

```yaml
network:
  version: 2
  ethernets:
    eth1:
      dhcp4: false
      dhcp6: false
      accept-ra: false
      link-local: []
      addresses:
        - 10.10.10.20/24
      optional: true
```

`netplan generate` and `netplan try` succeeded; existing SSH session remained active. UFW active, default deny incoming, allow outgoing; SSH permitted broadly. IPv4 and IPv6 forwarding both zero. THREAT01 reached 10.10.10.20 with 3/3 replies, 0% loss, mean 0.503 ms. DC01 and internet tests returned network unreachable after dual-interface deployment.

**Containment limitation:** direct route isolation is not proof of containment after target compromise. Before active attack simulations, disconnect the target external adapter or establish independently enforced isolation. Do not use the dual-homed baseline for unrestricted exploitation.

## Recovery baseline
All five VMs were gracefully shut down. Hyper-V checkpoints named `Session-07-Infrastructure-Baseline` were verified for DC01, WIN11-01, UBUNTU01, SIEM01 and THREAT01, created between 14:57:12 and 14:57:14 local time. Previous checkpoints retained. Checkpoints are not independent backups.

## Operational follow-up
- Windows Server evaluation expiration approaching (seven days displayed).
- Kali online updates pending; use controlled maintenance connectivity.
- Review SSSD LDAP sudo search scope warning.
- Investigate Wazuh rootcheck rule 510 concerning md5sum; generic alert is not proof of compromise.
- Establish independent backups and containment before attack simulations.
- Transition to practical engineering, security investigation, vulnerability management and operational troubleshooting; cloud and automation remain future extensions.

## Validation evidence

![wazuh agent registration validation ](screenshots/session-07/wazuh-agent-registration-validation.png)

![linux sudo event validation ](screenshots/session-07/linux-sudo-event-validation.png)

![windows authentication failure validation ](screenshots/session-07/windows-authentication-failure-validation.png)

![dc01 authentication failure validation ](screenshots/session-07/dc01-authentication-failure-validation.png)

![siem final health validation ](screenshots/session-07/siem-final-health-validation.png)

![threat final validation ](screenshots/session-07/threat-final-validation.png)

![firewall forwarding validation ](screenshots/session-07/firewall-forwarding-validation.png)

![ubuntu network validation ](screenshots/session-07/ubuntu-network-validation.png)

![infrastructure baseline checkpoints ](screenshots/session-07/infrastructure-baseline-checkpoints.png)
