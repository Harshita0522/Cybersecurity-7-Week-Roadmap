# SIEM Log Analysis and Investigation

## What is Log Analysis?
Log analysis involves examining recorded system and network activity to identify suspicious behaviour and security incidents.

## Important Investigation Fields
- Timestamp
- Username
- Source IP
- Destination IP
- Hostname
- Event ID
- Event status
- Process name

## Investigation 1: Brute Force
Multiple failed login attempts against one account may indicate brute-force activity.

Example SPL:

    index=main action=failure
    | stats count by src_ip username
    | sort - count

## Investigation 2: Password Spraying
A source IP attempts authentication against multiple accounts.

Example SPL:

    index=main action=failure
    | stats dc(username) as unique_users count by src_ip
    | where unique_users >= 4

## Investigation 3: Windows Process Investigation
Windows Event ID 4688 records process creation when the appropriate auditing is enabled.

Example:

    index=windows EventCode=4688
    | table _time Computer User NewProcessName ParentProcessName

## Investigation 4: Network Connections

Example SPL:

    index=network
    | stats count by src_ip dest_ip dest_port
    | sort - count

## Linux Authentication Investigation

Find failed SSH logins:

    sudo grep -i "failed password" /var/log/auth.log

Find successful SSH logins:

    sudo grep -i "accepted password" /var/log/auth.log

View recent SSH events:

    sudo journalctl -u ssh -n 50

## SOC Investigation Workflow
1. Receive alert.
2. Perform initial triage.
3. Collect evidence.
4. Correlate related events.
5. Assess suspicious activity.
6. Escalate or follow response procedures.
7. Document findings.

## SOC Relevance
Log analysis helps analysts identify suspicious authentication, process and network activity.
