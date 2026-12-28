# Sysinternals and Sysmon

## 1. Microsoft Sysinternals
Sysinternals is a collection of Microsoft utilities used for Windows troubleshooting, system administration and security investigation.

Official resource:
https://learn.microsoft.com/en-us/sysinternals/

## 2. Important Sysinternals Tools

| Tool | Purpose |
|---|---|
| Process Explorer | Advanced process investigation |
| Autoruns | Identifies automatic startup entries |
| TCPView | Displays TCP and UDP connections |
| PsList | Displays process information |
| Sigcheck | Inspects file signatures and version information |

## 3. Autoruns
Autoruns identifies programs and components configured to start automatically.
It can inspect:
- Logon entries.
- Scheduled tasks.
- Services.
- Drivers.
- Explorer extensions.
- Other startup locations.

SOC analysts use Autoruns to investigate suspicious persistence.

## 4. Process Explorer
Process Explorer provides detailed information about running processes, including:
- Process names.
- Process hierarchy.
- Executable paths.
- Loaded modules.
- Associated handles.

## 5. TCPView
TCPView displays active TCP and UDP endpoints and helps investigate network connections associated with processes.

## 6. Sysmon (System Monitor)
Sysmon is a Microsoft Sysinternals tool that records detailed system activity in Windows Event Logs.
It supports endpoint investigation and threat hunting.

## 7. Important Sysmon Event IDs

| Event ID | Description |
|---|---|
| 1 | Process creation |
| 3 | Network connection |
| 7 | Image loaded |
| 8 | CreateRemoteThread |
| 10 | Process access |
| 11 | File created |
| 12 | Registry object created or deleted |
| 13 | Registry value set |
| 22 | DNS query |

Event generation depends on the installed Sysmon configuration.

## 8. Sysmon Log Location

Open Event Viewer:

```powershell
eventvwr.msc
```

Navigate to:

Applications and Services Logs → Microsoft → Windows → Sysmon → Operational

## 9. Check Sysmon Installation

```powershell
Get-Service Sysmon*
```

Check available Sysmon event logs:

```powershell
Get-WinEvent -ListLog "*Sysmon*"
```

Inspect recent process creation events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Microsoft-Windows-Sysmon/Operational'
    Id=1
} -MaxEvents 10
```

If Sysmon is not installed, these inspection commands may return no results.

Official download:
https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon

## 10. SOC Relevance
Sysinternals and Sysmon help analysts:
- Investigate suspicious processes.
- Identify persistence mechanisms.
- Monitor network connections.
- Investigate registry modifications.
- Correlate endpoint activity.
- Perform threat hunting.

**Status:** Sysinternals and Sysmon fundamentals covered.
