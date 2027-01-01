# Endpoint Detection and Response (EDR)

## Objective
Understand EDR technology and its role in endpoint security and SOC operations.

## What is EDR?
Endpoint Detection and Response continuously monitors endpoint devices, detects suspicious activity, investigates threats and supports incident response.
Endpoints include:
- Laptops
- Desktops
- Servers
- Virtual machines

## How EDR Works
1. Endpoint devices generate activity.
2. EDR agents collect endpoint telemetry.
3. Detection systems analyse suspicious behaviour.
4. Alerts are generated.
5. SOC analysts investigate and respond.

## Important EDR Capabilities
- Endpoint monitoring.
- Threat detection.
- Process monitoring.
- File monitoring.
- Network monitoring.
- Threat hunting.
- Endpoint containment and response.

## Important EDR Platforms
1. Microsoft Defender for Endpoint.
2. CrowdStrike Falcon.
3. SentinelOne Singularity.

## EDR vs Antivirus vs SIEM

| Feature | Antivirus | EDR | SIEM |
|---|---|---|---|
| Malware detection | Yes | Yes | Through collected events |
| Endpoint monitoring | Limited | Extensive | Depends on telemetry |
| Log correlation | Limited | Endpoint-focused | Across sources |
| Investigation | Basic | Advanced endpoint investigation | Centralised investigation |
| Response | Basic protection | Endpoint response | Alerts and workflows |

## Windows Endpoint Investigation

Check Defender:

```powershell
Get-MpComputerStatus
Get-MpThreatDetection
```

Inspect processes:

```powershell
Get-Process
```

Inspect network connections:

```powershell
Get-NetTCPConnection
```

Inspect firewall profiles:

```powershell
Get-NetFirewallProfile
```

## SOC Investigation Scenario
Alert: Suspicious PowerShell execution.

1. Identify affected endpoint.
2. Check username and process.
3. Inspect command-line arguments.
4. Identify parent process.
5. Review network connections.
6. Correlate security logs.
7. Escalate or contain according to approved procedures.

## SOC Relevance
EDR helps analysts identify endpoint threats, investigate suspicious activity and support incident response.
