# MITRE ATT&CK Practical Mapping

## Objective
Understand attacker tactics and techniques and map suspicious behaviour to them.

Website: https://attack.mitre.org/

## Important Tactics
- Initial Access
- Execution
- Persistence
- Privilege Escalation
- Defense Evasion
- Credential Access
- Discovery
- Lateral Movement
- Exfiltration

## Important Techniques

| Technique | ID |
|---|---|
| Brute Force | T1110 |
| Phishing | T1566 |
| PowerShell | T1059.001 |
| Account Discovery | T1087 |
| System Information Discovery | T1082 |
| Remote Services | T1021 |
| Data Exfiltration | T1041 |

## Practical Mapping Example
Scenario: Repeated failed login attempts.
- Activity: Multiple failed logins.
- Tactic: Credential Access.
- Technique: T1110 – Brute Force.
- Evidence: Authentication logs, source IP and timestamps.

## SOC Relevance
MITRE ATT&CK provides a common framework for describing attacker behaviour and improving detection coverage.

Important: Map techniques based on evidence, not assumptions.
