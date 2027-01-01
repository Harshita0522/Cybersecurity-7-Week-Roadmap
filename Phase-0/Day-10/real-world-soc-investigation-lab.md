# Real-World SOC Investigation Lab

## Objective
Practise investigating suspicious PowerShell activity using Windows endpoint and security logs.

## Training Scenario
An EDR generates an alert:
- Host: DESKTOP-USER01
- Process: powershell.exe
- Parent process: winword.exe
- User: student
- Activity: Unusual PowerShell execution
- Event ID: 4688
- Status: Under investigation

This is a fictional training scenario. A suspicious parent-child process relationship does not independently prove malware.

## Step 1: Identify the Endpoint

```powershell
hostname
whoami
Get-Date
```

## Step 2: Investigate Processes

```powershell
Get-CimInstance Win32_Process |
Select-Object ProcessId, ParentProcessId, Name, ExecutablePath
```

## Step 3: Investigate Windows Events

Process creation:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4688
} -MaxEvents 20
```

PowerShell script block logging:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Microsoft-Windows-PowerShell/Operational'
    Id=4104
} -MaxEvents 20
```

## Step 4: Inspect Network Connections

```powershell
Get-NetTCPConnection |
Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, OwningProcess
```

Correlate owning process IDs with process information.

## Step 5: Check Microsoft Defender

```powershell
Get-MpThreatDetection
Get-MpComputerStatus
```

## Step 6: MITRE ATT&CK Mapping
Potential technique:
- T1059.001 – PowerShell.
- Tactic: Execution.

## Step 7: Incident Documentation

| Field | Finding |
|---|---|
| Incident Type | Suspicious PowerShell activity |
| Host | DESKTOP-USER01 |
| Process | powershell.exe |
| Parent | winword.exe |
| Event ID | 4688 |
| MITRE Technique | T1059.001 |
| Severity | High – initial alert |
| Status | Under investigation |

## SOC Response Workflow
1. Validate alert.
2. Identify affected endpoint.
3. Investigate process and parent process.
4. Review PowerShell logs.
5. Check network activity.
6. Correlate Defender detections.
7. Escalate when appropriate.
8. Document evidence.

## Safety
Do not execute suspicious commands or terminate processes without following authorised response procedures.
