# Day 10 SOC Revision and Investigation Workflow

## Objective
Revise the Day 10 topics and consolidate essential SOC investigation skills.

## Topics Covered
1. Advanced Windows Event Log Investigation.
2. Brute Force and Password Spraying.
3. Suspicious Process and PowerShell Investigation.
4. Malware Detection and Analysis.
5. Endpoint Detection and Response.
6. Threat Hunting.
7. Integrated SOC Investigation.

## Important Event IDs

| Event ID | Meaning |
|---|---|
| 4624 | Successful login |
| 4625 | Failed login |
| 4672 | Special privileges |
| 4688 | Process creation |
| 4720 | User creation |
| 4732 | Member added to security group |
| 4104 | PowerShell script block logging |
| 1102 | Security audit log cleared |

## Important Tools
- Splunk
- Microsoft Defender
- EDR platforms
- PowerShell
- Sysmon
- MITRE ATT&CK
- VirusTotal
- Wireshark
- Velociraptor

## Skills Developed
- Windows security log investigation.
- Authentication attack detection.
- Process investigation.
- PowerShell monitoring.
- Malware identification.
- Endpoint threat detection.
- Threat hunting.
- Incident reporting.

## Final SOC Investigation Workflow
1. Receive security alert.
2. Identify affected user and endpoint.
3. Collect Windows and endpoint logs.
4. Investigate suspicious processes and network connections.
5. Correlate threat intelligence.
6. Map suspicious behaviour to MITRE ATT&CK.
7. Escalate and document findings.

## Final Objective
An entry-level SOC analyst should be able to receive an alert, collect evidence, investigate suspicious activity, determine the next appropriate action and document findings professionally.
