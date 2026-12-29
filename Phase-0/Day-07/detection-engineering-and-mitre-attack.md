# Detection Engineering and MITRE ATT&CK

## What is Detection Engineering?
Detection engineering involves designing, testing, deploying and improving security detection rules.

## Common Detection Use Cases

### 1. Brute Force
Multiple failed authentication attempts against one account.

Relevant Windows Event ID: 4625.

### 2. Password Spraying
Authentication attempts against multiple accounts from one source.

Relevant Windows Event ID: 4625.

### 3. Privilege Escalation
Unexpected addition of an account to an administrator group.

Relevant Windows Event ID: 4732 for a local security-enabled group.

### 4. Suspicious PowerShell
Unusual encoded commands or suspicious script execution.

Relevant Windows Event ID: 4688 when process creation auditing is enabled.

### 5. Malware Activity
Suspicious file or process detection by endpoint security tools.

### 6. Data Exfiltration
Unusual outbound data transfers from internal systems.

## Example Detection Logic

Brute-force detection:

    index=windows EventCode=4625
    | bin _time span=5m
    | stats count by _time TargetUserName IpAddress
    | where count >= 10

Password spraying:

    index=windows EventCode=4625
    | stats dc(TargetUserName) as unique_users count by IpAddress
    | where unique_users >= 5

## MITRE ATT&CK
MITRE ATT&CK is a knowledge base describing adversary tactics and techniques.

Important tactics:
- Initial Access
- Execution
- Persistence
- Privilege Escalation
- Defense Evasion
- Credential Access
- Discovery
- Lateral Movement
- Exfiltration

Official reference: https://attack.mitre.org/

## Detection Rule Lifecycle
1. Identify threat.
2. Identify log sources.
3. Define detection logic.
4. Create detection rule.
5. Test using sample events.
6. Tune false positives.
7. Deploy the rule.
8. Monitor and improve.

## Important Terms
- Threshold: Number of events required to trigger a rule.
- Time Window: Period during which events are counted.
- Baseline: Normal activity used for comparison.
- Tuning: Improving detection rules.
- Detection Coverage: Threat behaviours that can be detected.

## SOC Relevance
Detection engineering improves threat visibility and helps SOC teams identify malicious activity efficiently.
