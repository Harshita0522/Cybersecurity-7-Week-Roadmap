# Advanced Windows Event Log Investigation

## Objective
Understand Windows Security Event Logs and investigate suspicious activities using Event Viewer and PowerShell.

## Important Event IDs

| Event ID | Meaning |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Account logged off |
| 4648 | Explicit credentials used |
| 4672 | Special privileges assigned |
| 4688 | Process creation |
| 4720 | User account created |
| 4722 | User account enabled |
| 4726 | User account deleted |
| 4732 | Member added to security group |
| 1102 | Security audit log cleared |
| 4798 | Local group membership enumerated |

## Open Event Viewer
Run:

```powershell
eventvwr.msc
```

Navigate to Windows Logs > Security.

## PowerShell Investigation

```powershell
Get-WinEvent -LogName Security -MaxEvents 20
```

Find failed logins:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4625
} -MaxEvents 20
```

Find successful logins:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4624
} -MaxEvents 20
```

Find account creation:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4720
} -MaxEvents 20
```

## SOC Investigation Fields
- Account name
- Source workstation
- Source IP, when available
- Logon type
- Timestamp
- Process information
- Subject and target account

## SOC Relevance
Windows Event Logs help identify authentication attacks, suspicious account activity, privilege changes and possible security log tampering.

Note: Event availability depends on audit policy and log permissions.
