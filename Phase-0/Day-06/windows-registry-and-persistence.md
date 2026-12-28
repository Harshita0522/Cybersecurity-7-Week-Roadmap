# Windows Registry and Persistence

## 1. Windows Registry
The Windows Registry is a hierarchical database that stores configuration settings for Windows, hardware, users and applications.

Open Registry Editor:

```powershell
regedit
```

## 2. Important Registry Hives

| Hive | Purpose |
|---|---|
| HKEY_LOCAL_MACHINE (HKLM) | System-wide configuration |
| HKEY_CURRENT_USER (HKCU) | Current user's settings |
| HKEY_CLASSES_ROOT (HKCR) | File associations and COM information |
| HKEY_USERS (HKU) | Loaded user profiles |
| HKEY_CURRENT_CONFIG (HKCC) | Current hardware profile |

## 3. Registry Persistence
Attackers may abuse registry locations to make programs launch automatically.

Important locations:

Current user Run key:

```text
HKCU\Software\Microsoft\Windows\CurrentVersion\Run
```

Machine-wide Run key:

```text
HKLM\Software\Microsoft\Windows\CurrentVersion\Run
```

RunOnce key:

```text
HKCU\Software\Microsoft\Windows\CurrentVersion\RunOnce
```

## 4. PowerShell Registry Investigation

Inspect current-user startup entries:

```powershell
Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run"
```

Inspect machine-wide startup entries:

```powershell
Get-ItemProperty "HKLM:\Software\Microsoft\Windows\CurrentVersion\Run"
```

Inspect RunOnce:

```powershell
Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\RunOnce"
```

These commands inspect registry data without modifying it.

## 5. Common Persistence Mechanisms
- Registry Run keys.
- Scheduled tasks.
- Startup folders.
- Windows services.
- Logon scripts.
- Malicious or unauthorized drivers.

## 6. SOC Investigation
Investigate:
- Unfamiliar executable paths.
- Unexpected scripts.
- Unusual command-line arguments.
- Unknown startup applications.
- Suspicious scheduled tasks.
- Unauthorized service configurations.

**Status:** Windows Registry and Persistence covered.
