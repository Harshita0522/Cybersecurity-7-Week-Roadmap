# Windows Processes and Services

## 1. Windows Processes
A process is a running instance of a program.

Examples:

| Process | Purpose |
|---|---|
| explorer.exe | Windows File Explorer |
| chrome.exe | Google Chrome |
| powershell.exe | PowerShell |
| svchost.exe | Hosts Windows services |
| lsass.exe | Local Security Authority process |

## 2. Important Process Terms
- PID: Process ID.
- PPID: Parent Process ID.
- Executable Path: Location of the program.
- Command Line: Arguments used to launch a process.
- Parent-Child Relationship: Identifies which process launched another process.

## 3. PowerShell Process Investigation

List running processes:

```powershell
Get-Process
```

Find a process:

```powershell
Get-Process -Name chrome
```

Find processes using the most CPU:

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
```

View process details:

```powershell
Get-CimInstance Win32_Process |
Select-Object ProcessId, ParentProcessId, Name, ExecutablePath
```

## 4. Windows Services
A service is a background program that provides functionality to Windows or applications.
Examples:
- Windows Update.
- Windows Defender.
- Print Spooler.
- Windows Event Log.

List services:

```powershell
Get-Service
```

Inspect Event Log service:

```powershell
Get-Service -Name EventLog
```

Inspect service configuration:

```powershell
Get-CimInstance Win32_Service |
Select-Object Name, State, StartMode, StartName
```

List running services:

```powershell
Get-Service | Where-Object {$_.Status -eq "Running"}
```

## 5. Task Scheduler
Task Scheduler automatically runs programs based on triggers.

Examples:
- System startup.
- User logon.
- Scheduled time.
- Specific system events.

List scheduled tasks:

```powershell
Get-ScheduledTask
```

Inspect task names and states:

```powershell
Get-ScheduledTask |
Select-Object TaskName, TaskPath, State
```

Inspect scheduled task actions:

```powershell
Get-ScheduledTask | ForEach-Object {
    $_.Actions | Select-Object Execute, Arguments
}
```

## 6. Startup Programs
Startup programs launch automatically during startup or user sign-in.
Inspect startup entries:

```powershell
Get-CimInstance Win32_StartupCommand |
Select-Object Name, Command, Location, User
```

## 7. SOC Relevance
SOC analysts investigate:
- Suspicious processes.
- Unusual parent-child relationships.
- Unexpected executable paths.
- Unauthorized services.
- Suspicious scheduled tasks.
- Startup persistence mechanisms.

**Status:** Windows Processes and Services covered.
