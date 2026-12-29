# SIEM Correlation and Alert Management

## What is Correlation?
Correlation connects multiple security events to identify suspicious patterns.

Example:
- Multiple failed login attempts.
- A successful login from the same source.
- Unusual activity after authentication.

This may indicate account compromise.

## Correlation Rule Components
1. Detection condition
2. Threshold
3. Time window
4. Grouping fields
5. Alert action

## What is a SIEM Alert?
An alert is a notification generated when a detection rule identifies potentially suspicious activity.

Common alert fields:
- Alert name
- Severity
- Timestamp
- Source IP
- Destination IP
- Username
- Hostname
- Event description

## Alert Severity
- Critical: Immediate serious threat.
- High: Serious potential compromise.
- Medium: Suspicious activity requiring investigation.
- Low: Limited security concern.
- Informational: Security-relevant notification.

## True and False Positives
- True Positive: Correctly identifies suspicious or malicious activity.
- False Positive: Legitimate activity incorrectly identified as suspicious.
- True Negative: Normal activity correctly produces no alert.
- False Negative: Malicious activity is not detected.

## Common Detection Use Cases
- Brute-force attacks.
- Password spraying.
- Privilege escalation.
- Suspicious PowerShell execution.
- Malware detection.
- Possible data exfiltration.

## Alert Triage
1. Receive alert.
2. Review severity.
3. Identify affected user and host.
4. Examine related logs.
5. Correlate events.
6. Assess threat.
7. Escalate or close according to policy.
8. Document findings.

## SOC Relevance
Correlation and alert management help analysts identify potential threats and prioritize investigations.
