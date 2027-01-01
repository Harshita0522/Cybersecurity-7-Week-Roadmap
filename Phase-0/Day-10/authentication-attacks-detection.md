# Authentication Attacks Detection

## Objective
Understand and detect brute-force attacks and password spraying.

## 1. Brute-Force Attack
An attacker repeatedly tries different passwords against one account.

Important Event ID: 4625 – Failed logon.

## 2. Password Spraying
An attacker tries a small number of commonly used passwords against multiple accounts.

## Difference

| Feature | Brute Force | Password Spraying |
|---|---|---|
| Target | One or few accounts | Multiple accounts |
| Passwords | Many | Few common passwords |
| Pattern | Repeated failures | Failures across users |
| Goal | Guess a password | Avoid account lockouts |

## Windows Investigation

Find failed logins:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4625
} -MaxEvents 50
```

Extract timestamps and messages:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4625
} -MaxEvents 20 |
Select-Object TimeCreated, Id, Message
```

Check successful logins:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4624
} -MaxEvents 20
```

## Splunk Detection

Brute-force detection:

```spl
index=windows EventCode=4625
| stats count by IpAddress, TargetUserName
| where count >= 10
```

Password-spraying detection:

```spl
index=windows EventCode=4625
| stats dc(TargetUserName) as unique_users
  count by IpAddress
| where unique_users >= 5
```

## Detection Indicators
- Repeated failed logins.
- One IP targeting multiple accounts.
- Failed logins followed by success.
- Unusual login times.
- Repeated account lockouts.

## SOC Response
1. Identify source IP.
2. Identify targeted accounts.
3. Review failed and successful logins.
4. Check whether activity is legitimate.
5. Escalate suspicious activity.
6. Document evidence.

Important: Failed logins alone do not confirm an attack.
