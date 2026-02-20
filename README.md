# 🎯 MITRE ATT&CK Framework Quick Reference

## Common Tactics & Techniques for SOC Analysts

### TA0001: Initial Access
| Technique ID | Name | Common Indicators |
|--------------|------|-------------------|
| T1566 | Phishing | Suspicious email attachments/links |
| T1190 | Exploit Public App | Unusual web traffic patterns |
| T1078 | Valid Accounts | Unusual login times/locations |

### TA0002: Execution
| Technique ID | Name | Common Indicators |
|--------------|------|-------------------|
| T1059 | Command & Scripting | PowerShell/cmd.exe execution |
| T1204 | User Execution | Document macros, suspicious downloads |
| T1047 | Windows Management | WMI activity from non-admin |

### TA0005: Defense Evasion
| Technique ID | Name | Common Indicators |
|--------------|------|-------------------|
| T1070 | Indicator Removal | Event log clearing |
| T1562 | Impair Defenses | AV/EDR service stoppage |
| T1036 | Masquerading | Legitimate-looking malicious files |

### TA0006: Credential Access
| Technique ID | Name | Common Indicators |
|--------------|------|-------------------|
| T1110 | Brute Force | Multiple failed logins |
| T1003 | OS Credential Dumping | LSASS access attempts |
| T1555 | Cred from Password Stores | Browser password access |

### TA0008: Lateral Movement
| Technique ID | Name | Common Indicators |
|--------------|------|-------------------|
| T1021 | Remote Services | RDP/SSH from unusual sources |
| T1570 | Lateral Tool Transfer | File transfers between hosts |
| T1080 | Taint Shared Content | Modified network shares |

## Quick Investigation Questions by Tactic

### When you see an alert, ask:
1. **Initial Access**: How did they get in? Email? Web? Remote access?
2. **Execution**: What ran? When? As who?
3. **Persistence**: Could they come back? Scheduled tasks? Registry?
4. **Privilege Escalation**: Did they gain more rights?
5. **Defense Evasion**: Did they try to hide?
6. **Credential Access**: Did they steal passwords?
7. **Discovery**: What did they look for?
8. **Lateral Movement**: Did they jump to other hosts?
9. **Collection**: Did they gather data?
10. **Command & Control**: How are they talking out?
11. **Exfiltration**: Did data leave?
12. **Impact**: Did they damage anything?

## Common Tools for Investigation
- **Wazuh/Splunk**: Log queries
- **Sysmon**: Process/network tracking
- **OSQuery**: Endpoint visibility
- **VirusTotal**: Hash/IP reputation
- **ANY.RUN**: Sandbox analysis# SOC-Analyst-Portfolio
