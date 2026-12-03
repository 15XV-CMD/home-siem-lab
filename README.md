# Home SIEM Lab (Wazuh)

A virtual Security Operations Centre built to practise threat detection, alert triage and
detection engineering. I deployed a Wazuh SIEM, onboarded Windows and Linux-style endpoints,
simulated real attack techniques, analysed the alerts, and wrote custom detection rules to close the gaps I found.

## Lab Architecture

```mermaid
flowchart LR
    subgraph Host["Windows 11 Host · VMware Workstation Pro · NAT 192.168.151.0/24"]
        K["Kali Linux<br/>Attacker"]
        W["WIN11-VICTIM<br/>Windows 11 + Sysmon<br/>Wazuh agent"]
        S["Wazuh Server<br/>192.168.151.10<br/>Indexer · Manager · Dashboard"]
    end
    K -- "simulated attacks" --> W
    W -- "logs & events (1514/TCP)" --> S
    A["Analyst browser<br/>(host)"] -- "HTTPS 443" --> S
```

## Environment
| Component | Role |
|---|---|
| Wazuh 4.14 (Ubuntu Server, static IP) | SIEM: indexer, manager, dashboard |
| Windows 11 Enterprise + Sysmon | Monitored endpoint (WIN11-VICTIM) |
| Kali Linux | Attacker |
| VMware Workstation Pro | Virtualisation |

## What I did
- Deployed Wazuh and onboarded a Windows endpoint with Sysmon for detailed process logging
- Simulated and detected four attack scenarios, mapped to MITRE ATT&CK
- Analysed each alert: what fired, what was missed, and whether the MITRE mapping was accurate
- Wrote two custom Wazuh rules to detect attacks the defaults under-scored
- Troubleshot real operational issues (service start failures, SMB rate limiting, Defender blocking)

## Attacks & detections
| # | Attack | Key detection | Write-up |
|---|---|---|---|
| 01 | Nmap recon + SMB brute force | Event 4625, brute-force correlation (rule 60204) | [link](attacks/01-recon-and-smb-bruteforce.md) |
| 02 | Hidden admin account (persistence) | Events 4720/4732 (rule 60154, level 12) | [link](attacks/02-persistence-admin-account.md) |
| 03 | Suspicious PowerShell | Encoded command (rule 92057, level 12) | [link](attacks/03-suspicious-powershell.md) |
| 04 | Custom detection rules | My rules 100100/100101 (level 12) | [link](attacks/04-custom-detection-rules.md) |

## Key findings
- Default rules sometimes map attacks to questionable MITRE techniques (e.g. failed logons → T1531
  instead of T1110); an analyst relying on them could misread an attacker's intent.
- Common techniques (fileless download cradles, evasion flags) were under-detected by default and
  needed custom rules.
- Windows 11's built-in defences (SMB auth rate limiter, Defender) meaningfully slowed or blocked
  attacks — defence in depth in action.

## Skills demonstrated
SIEM deployment & administration, log analysis, alert triage, detection engineering (custom rules),
MITRE ATT&CK mapping, attack simulation, and Linux/Windows troubleshooting.


## Lessons learned
A very difficult area I encountered was the wazuh indexer failing to start repeatedly.After some troubshooting,I had managed to trace the source of the probelm to the service taking longer than what systmed's default allowed a low-memory VM.This was fixed with both a clean shutdown and a timeout overide. My attack had also reacted in ways I didnt anticipate:Windows 11's default smb rate limit severly slowed my brute force efforts,and defender outright blocked my powershell download.This taught me that system must cover multiple layers of defence,not only at a single point.My biggest lesson is that a detection is only useful if its loud enough to be noticed:several real techniques only triggered low-severity alerts by default, so I wrote my own rules to catch them at high severity.By doing that, and being able to explain exactly why each rule fires,




**Status:** Completed