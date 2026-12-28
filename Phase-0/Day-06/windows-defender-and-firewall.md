# Windows Defender and Firewall

## 1. Microsoft Defender
Microsoft Defender Antivirus is a built-in Windows security solution that provides protection against malware and other threats.
Important functions:
- Malware detection.
- Real-time protection.
- Threat quarantine and remediation.
- Security intelligence updates.
- File and application scanning.

## 2. Defender PowerShell Commands

Check Defender status:

```powershell
Get-MpComputerStatus
```

Check real-time protection:

```powershell
(Get-MpComputerStatus).RealTimeProtectionEnabled
```

View detected threats:

```powershell
Get-MpThreatDetection
```

View Defender preferences:

```powershell
Get-MpPreference
```

## 3. Windows Firewall
Windows Firewall monitors and controls incoming and outgoing network traffic based on security rules.

### Firewall Profiles

| Profile | Purpose |
|---|---|
| Domain | Organization-managed networks |
| Private | Trusted networks |
| Public | Untrusted networks |

### Important Terms
- Inbound: Traffic entering the computer.
- Outbound: Traffic leaving the computer.
- Allow: Permits traffic.
- Block: Denies traffic.

## 4. Firewall PowerShell Commands

Check firewall profiles:

```powershell
Get-NetFirewallProfile
```

List enabled rules:

```powershell
Get-NetFirewallRule -Enabled True |
Select-Object DisplayName, Direction, Action, Profile
```

View inbound rules:

```powershell
Get-NetFirewallRule -Direction Inbound |
Select-Object DisplayName, Enabled, Action
```

View outbound rules:

```powershell
Get-NetFirewallRule -Direction Outbound |
Select-Object DisplayName, Enabled, Action
```

## 5. Endpoint Detection and Response (EDR)
EDR monitors endpoint activity and supports threat detection, investigation and response.
Examples:
- Microsoft Defender for Endpoint.
- CrowdStrike Falcon.
- SentinelOne.

EDR collects information about:
- Process execution.
- Network connections.
- File modifications.
- Login activity.
- Security alerts.

## 6. Antivirus vs EDR

| Antivirus | EDR |
|---|---|
| Focuses on malware prevention and detection | Provides broader endpoint monitoring |
| Detects and blocks threats | Supports investigation and response |
| Primarily protects against malicious files and behavior | Correlates endpoint activity and alerts |

## 7. Windows Security Auditing

Check audit policies:

```powershell
auditpol /get /category:*
```

Check process creation auditing:

```powershell
auditpol /get /subcategory:"Process Creation"
```

Process creation Event ID 4688 depends on the relevant auditing policy.

## 8. SOC Relevance
SOC analysts investigate:
- Defender threat detections.
- Firewall rule changes.
- Unexpected network activity.
- Suspicious executable files.
- Endpoint security alerts.

Calculate a file's SHA-256 hash:

```powershell
Get-FileHash "C:\Path\Suspicious.exe" -Algorithm SHA256
```

Never execute suspicious files just to test them.

**Status:** Windows Defender and Firewall covered.
