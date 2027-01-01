# Suspicious Process and PowerShell Investigation

## Objective
Learn how SOC analysts investigate suspicious Windows processes and PowerShell activity.

## Common Windows Processes
- explorer.exe
- chrome.exe
- powershell.exe
- cmd.exe
- svchost.exe
- lsass.exe

## Important Event IDs

| Event ID | Meaning |
|---|---|
| 4688 | Process creation |
| 400 | PowerShell engine started |
| 403 | PowerShell engine stopped |
| 4103 | Module logging |
| 4104 | Script block logging |

## PowerShell Process Investigation

List processes:

```powershell
Get-Process
```

Find PowerShell processes:

```powershell
Get-Process -Name powershell
```

Inspect process details:

```powershell
Get-CimInstance Win32_Process |
Select-Object ProcessId, ParentProcessId, Name, ExecutablePath
```

Find high CPU processes:

```powershell
Get-Process |
Sort-Object CPU -Descending |
Select-Object -First 10
```

## PowerShell Log Investigation

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-PowerShell/Operational' -MaxEvents 20
```

Find script block events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Microsoft-Windows-PowerShell/Operational'
    Id=4104
} -MaxEvents 20
```

## Suspicious Activity Indicators
- Unexpected encoded commands.
- Unusual parent-child process relationships.
- Execution from suspicious directories.
- Unexpected network connections.
- Unusual user activity.

## SOC Investigation Workflow
1. Identify process and PID.
2. Check executable path.
3. Identify parent process.
4. Check associated user.
5. Inspect command-line arguments.
6. Review network connections.
7. Correlate security events.

Safety: Investigate suspicious commands as text. Do not execute unknown payloads.
