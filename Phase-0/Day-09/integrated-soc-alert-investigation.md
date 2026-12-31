# Integrated SOC Alert Investigation

## Objective
Combine SIEM, endpoint, network and threat intelligence evidence in one investigation.

## Training Scenario
A SIEM generates an alert:
- Alert: Multiple failed login attempts.
- Account: admin.
- Source IP: 203.0.113.50.
- Failed attempts: 25.
- Time window: 5 minutes.
- Possible activity: Brute-force attempt.

Note: The IP is reserved for documentation and training.

## Investigation Steps

### 1. Authentication Logs

```bash
sudo grep -i "failed password" /var/log/auth.log
sudo grep -i "failed password" /var/log/auth.log | wc -l
last
```

### 2. Successful Login Check

```bash
sudo grep -i "accepted password" /var/log/auth.log
```

### 3. Network Investigation

```bash
ss -ant
sudo tcpdump -i any -c 20
```

### 4. Threat Intelligence
Use VirusTotal and AbuseIPDB to investigate indicators when appropriate.

### 5. MITRE Mapping
Possible technique: T1110 – Brute Force.

## Investigation Findings
Repeated failed logins may indicate a brute-force attempt. A successful compromise must be established separately through additional evidence.

## SOC Response
1. Validate the alert.
2. Collect evidence.
3. Correlate authentication events.
4. Investigate indicators.
5. Escalate when necessary.
6. Document findings.

## Precaution
Follow approved incident response procedures before taking containment actions.
