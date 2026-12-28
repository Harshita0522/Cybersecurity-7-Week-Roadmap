# Windows SOC Investigation Lab

## 1. Scenario
You are working as a Level 1 SOC Analyst. A monitoring system has flagged unusual activity on a Windows computer.
Your responsibility is to collect evidence, investigate the activity and document findings.

## 2. Step 1 – Identify the Computer and User

```powershell
hostname
whoami
Get-Date
```

Purpose:
- Identify the affected computer.
- Identify the logged-in user.
- Record investigation time.

## 3. Step 2 – Investigate Running Processes

```powershell
Get-Process |
Sort-Object CPU -Descending |
Select-Object -First 15 Name, Id, CPU
```

Inspect process details:

```powershell
Get-CimInstance Win32_Process |
Select-Object ProcessId, ParentProcessId, Name, ExecutablePath
```

Investigate:
- Unfamiliar processes.
- Unusual executable paths.
- Suspicious parent-child relationships.

## 4. Step 3 – Investigate Network Connections

```powershell
Get-NetTCPConnection |
Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, OwningProcess
```

Investigate process-associated network connections:

```powershell
Get-NetTCPConnection |
ForEach-Object {
    $connection = $_
    $process = Get-Process -Id $connection.OwningProcess -ErrorAction SilentlyContinue

    [PSCustomObject]@{
        Process = $process.ProcessName
        PID = $connection.OwningProcess
        RemoteIP = $connection.RemoteAddress
        RemotePort = $connection.RemotePort
        State = $connection.State
    }
}
```

Look for unexpected external connections and investigate their context.

## 5. Step 4 – Investigate User Accounts

List local users:

```powershell
Get-LocalUser
```

Inspect local Administrators:

```powershell
Get-LocalGroupMember -Group "Administrators"
```

Investigate unfamiliar accounts and unexpected administrative privileges.

## 6. Step 5 – Investigate Security Events
Find failed logins from the last 24 hours:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4625
    StartTime=(Get-Date).AddDays(-1)
} -MaxEvents 20
```

Find successful logins:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4624
    StartTime=(Get-Date).AddDays(-1)
} -MaxEvents 20
```

Investigate newly created accounts from the last seven days:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4720
    StartTime=(Get-Date).AddDays(-7)
} -MaxEvents 20
```

## 7. Step 6 – Investigate Persistence

Inspect startup entries:

```powershell
Get-CimInstance Win32_StartupCommand |
Select-Object Name, Command, Location, User
```

Inspect scheduled tasks:

```powershell
Get-ScheduledTask |
Where-Object {$_.State -ne "Disabled"} |
Select-Object TaskName, TaskPath, State
```

Inspect running services:

```powershell
Get-CimInstance Win32_Service |
Where-Object {$_.State -eq "Running"} |
Select-Object Name, StartName, PathName
```

## 8. Step 7 – Check Endpoint Protection

Check Microsoft Defender:

```powershell
Get-MpComputerStatus |
Select-Object AntivirusEnabled, RealTimeProtectionEnabled
```

Check firewall:

```powershell
Get-NetFirewallProfile |
Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
```

## 9. SOC Investigation Workflow
1. Receive and validate the security alert.
2. Identify the affected computer and user.
3. Collect process and network information.
4. Investigate accounts and privileges.
5. Analyze relevant Windows Event Logs.
6. Investigate startup entries, services and scheduled tasks.
7. Correlate evidence and assess severity.
8. Escalate or contain according to authorization.
9. Document the investigation findings.

## 10. Important Investigation Principles
- Do not assume every unusual process is malicious.
- Correlate timestamps and related events.
- Verify executable paths and digital signatures.
- Preserve relevant evidence.
- Follow organizational incident response procedures.
- Never execute suspicious files just to test them.
- Do not disable security controls or clear logs during an investigation.

**Status:** Windows SOC Investigation Lab covered.
