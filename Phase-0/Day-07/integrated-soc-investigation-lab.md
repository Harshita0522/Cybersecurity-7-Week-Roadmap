# Integrated SOC Investigation Lab

## Scenario
A SIEM generates a high-priority alert for multiple failed logins followed by a successful login.

### Initial Alert Details
- Account: administrator
- Source IP: 10.0.0.25
- Activity: Multiple failed logins and one successful login.
- Assessment: Possible account compromise.

## Step 1: Identify the System

Windows:

    hostname
    whoami
    Get-Date

Linux:

    hostname
    whoami
    date
    ip addr

## Step 2: Investigate Windows Authentication

Failed logins:

    Get-WinEvent -FilterHashtable @{
        LogName='Security'
        Id=4625
    } -MaxEvents 20

Successful logins:

    Get-WinEvent -FilterHashtable @{
        LogName='Security'
        Id=4624
    } -MaxEvents 20

## Step 3: Investigate Linux Authentication

    sudo grep -i "failed password" /var/log/auth.log

    sudo grep -i "accepted password" /var/log/auth.log

    sudo journalctl -u ssh -n 50

## Step 4: Inspect Processes

Windows:

    Get-Process |
    Sort-Object CPU -Descending |
    Select-Object -First 15

Linux:

    ps aux --sort=-%cpu | head

## Step 5: Inspect Network Connections

Windows:

    Get-NetTCPConnection

Linux:

    ss -ant

    sudo lsof -i -P -n

## Step 6: Review Important Windows Event IDs
- 4624: Successful login.
- 4625: Failed login.
- 4672: Special privileges assigned.
- 4688: Process creation.
- 4720: User account created.
- 4732: Member added to local security-enabled group.
- 1102: Security audit log cleared.

## Step 7: SIEM Investigation

Failed logins:

    index=windows EventCode=4625
    | stats count by TargetUserName IpAddress

Successful logins:

    index=windows EventCode=4624
    | table _time TargetUserName IpAddress LogonType

Process creation:

    index=windows EventCode=4688
    | table _time Computer User NewProcessName ParentProcessName

## Step 8: Incident Assessment
Investigate:
- Authentication activity.
- Suspicious processes.
- Unexpected administrator activity.
- Unusual network connections.
- Related security events.

## Step 9: Incident Documentation
Record:
- Incident name.
- Severity.
- Affected account.
- Source IP.
- Evidence collected.
- Investigation findings.
- Recommended actions.
- Escalation status.

## Final SOC Workflow
Security Event → SIEM Collection → Detection Alert → L1 Triage → Investigation → Escalation → Resolution → Documentation

## Safety
Only investigate systems you own or are authorized to monitor. Do not disable security controls or perform containment actions without authorization.
