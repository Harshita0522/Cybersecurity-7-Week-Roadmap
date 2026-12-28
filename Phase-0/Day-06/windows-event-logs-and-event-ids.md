# Windows Event Logs and Security Event IDs

## 1. Introduction
Windows Event Logs record activities related to the operating system, applications and security.
SOC analysts use these logs to investigate suspicious activities and security incidents.

## 2. Windows Event Viewer

Open Event Viewer:

```powershell
eventvwr.msc
```

Navigate to:

Event Viewer → Windows Logs

| Log | Purpose |
|---|---|
| Application | Application-related events |
| Security | Logins and security activities |
| System | Operating system and service events |
| Setup | Windows installation and updates |
| Forwarded Events | Events received from other computers |

## 3. Important Windows Security Event IDs

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Account logged off |
| 4648 | Logon using explicit credentials |
| 4672 | Special privileges assigned |
| 4688 | New process created |
| 4720 | User account created |
| 4722 | User account enabled |
| 4726 | User account deleted |
| 4732 | Member added to security-enabled local group |
| 4733 | Member removed from security-enabled local group |
| 4798 | User's local group membership enumerated |
| 1102 | Security audit log cleared |

Event generation depends on the applicable Windows auditing configuration.

## 4. Understanding Event ID 4798
Event ID 4798 indicates that a process enumerated a user's local group membership.
It is not automatically malicious.
Investigate:
- Subject account.
- Target user.
- Process information.
- Event timestamp.
- Whether the activity is expected.
- Unusual frequency or patterns.

## 5. PowerShell Event Log Investigation

List available event logs:

```powershell
Get-WinEvent -ListLog *
```

View recent Security events:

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

Investigate Event ID 4798:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4798
} -MaxEvents 20
```

Search multiple Event IDs:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4624,4625,4672,4688,4798
} -MaxEvents 50
```

Inspect event details:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4625
} -MaxEvents 1 | Format-List *
```

## 6. Important Event Properties
- TimeCreated: Event timestamp.
- Id: Event ID.
- ProviderName: Event source.
- MachineName: Computer that recorded the event.
- Message: Event details.

## 7. SOC Investigation Scenario
Suppose a computer records several failed logins followed by a successful login and an event showing special privileges assigned.
A SOC analyst should investigate the account, source information, timestamps and surrounding activity.

This pattern requires investigation but does not independently prove an attack.

**Status:** Windows Event Logs and Event IDs covered.
