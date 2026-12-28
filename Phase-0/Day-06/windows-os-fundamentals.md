# Windows OS Fundamentals

## 1. Introduction
Windows is an operating system developed by Microsoft. It manages hardware, software, memory, processes, users and system resources.

## 2. Windows Architecture

Important components:
- **User Mode:** Runs applications and user-level processes.
- **Kernel Mode:** Runs core operating system components with privileged access.
- **Windows Kernel:** Handles low-level system operations, scheduling and interrupts.
- **HAL (Hardware Abstraction Layer):** Provides an abstraction between hardware and the operating system.
- **Device Drivers:** Allow Windows to communicate with hardware devices.
- **Windows Services:** Background programs that provide system functionality.

## 3. Windows File Systems

| File System | Description |
|---|---|
| NTFS | Supports permissions, encryption and journaling |
| FAT32 | Older file system with a 4 GB maximum individual file size |
| exFAT | Designed for flash storage and large files |

## 4. Important Windows Directories

| Directory | Purpose |
|---|---|
| C:\Windows | Windows operating system files |
| C:\Users | User profiles |
| C:\Program Files | Installed 64-bit applications (typically) |
| C:\Program Files (x86) | Installed 32-bit applications (typically) |
| C:\ProgramData | Application data shared across users |
| C:\Windows\System32 | Important Windows system components |

## 5. Windows Account Types
- Administrator
- Standard User
- Guest
- Local Account
- Microsoft Account
- Domain Account
- Service Account

## 6. PowerShell Practical Commands

```powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber
```

```powershell
whoami
whoami /all
```

```powershell
Get-LocalUser
Get-LocalGroup
```

```powershell
Get-Volume
```

```powershell
(Get-Date) - (Get-CimInstance Win32_OperatingSystem).LastBootUpTime
```

## 7. SOC Relevance
Windows fundamentals help SOC analysts understand:
- System architecture.
- User accounts and privileges.
- Windows processes and services.
- File system activity.
- Unauthorized software and system modifications.

**Status:** Windows OS Fundamentals covered.


