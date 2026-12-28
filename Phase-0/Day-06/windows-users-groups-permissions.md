# Windows Users, Groups and Permissions

## 1. Windows User Accounts

Windows supports different account types:
- Administrator: Can perform administrative operations.
- Standard User: Has limited system privileges.
- Guest: Restricted account, if enabled.
- Service Account: Used by applications and background services.

## 2. Important Windows Groups

| Group | Purpose |
|---|---|
| Administrators | Administrative privileges |
| Users | Standard user permissions |
| Guests | Restricted access |
| Remote Desktop Users | Remote desktop sign-in permissions |
| Backup Operators | Backup and restore privileges |

## 3. NTFS Permissions
NTFS permissions control access to files and folders.

| Permission | Meaning |
|---|---|
| Full Control | Complete access |
| Modify | Read, write, modify and delete |
| Read & Execute | Read and execute files |
| List Folder Contents | View folder contents |
| Read | View file contents |
| Write | Create or modify files |

Permissions may be inherited from parent folders. Effective access depends on the user's permissions and group memberships.

## 4. User Account Control (UAC)
UAC is a Windows security feature that helps prevent unauthorized system-level changes.
When an application requests administrative privileges, Windows may display a UAC prompt.

Examples:
- Installing software.
- Modifying protected system settings.
- Running administrative tools.

## 5. PowerShell Practical Commands

List local users:

```powershell
Get-LocalUser
```

List local groups:

```powershell
Get-LocalGroup
```

View Administrators group members:

```powershell
Get-LocalGroupMember -Group "Administrators"
```

Check current identity:

```powershell
whoami /all
```

Inspect file permissions:

```powershell
icacls C:\Windows\System32
```

Inspect user profile permissions:

```powershell
icacls $env:USERPROFILE
```

Check administrative privileges:

```powershell
([Security.Principal.WindowsPrincipal] [Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
```

## 6. Important Security Event IDs

| Event ID | Description |
|---|---|
| 4720 | User account created |
| 4722 | User account enabled |
| 4725 | User account disabled |
| 4726 | User account deleted |
| 4732 | Member added to security-enabled local group |
| 4733 | Member removed from security-enabled local group |
| 4672 | Special privileges assigned to a new logon |

## 7. SOC Relevance
SOC analysts investigate:
- Unauthorized administrator accounts.
- Suspicious group membership changes.
- Excessive file permissions.
- Privilege escalation.
- Unauthorized access to sensitive files.

**Status:** Windows Users, Groups and Permissions covered.
