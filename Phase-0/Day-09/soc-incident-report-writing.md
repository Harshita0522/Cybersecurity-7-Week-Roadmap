# SOC Incident Report Writing

## Objective
Learn professional incident documentation and ticket handling.

## Incident Report Template

| Field | Details |
|---|---|
| Incident ID | SOC-2026-001 |
| Incident Type | Brute-force attempt |
| Severity | High |
| Affected Account | admin |
| Source IP | 203.0.113.50 |
| MITRE Technique | T1110 |
| Status | Under investigation |

## Incident Description
Multiple failed authentication attempts were reported against the admin account within a short period.

## Evidence Collected
- Authentication logs.
- Source IP information.
- Login timestamps.
- Network activity.

## Investigation Findings
Repeated login failures may indicate a brute-force attempt. Successful account compromise has not been established.

## Recommended Next Steps
- Review successful login events.
- Check account activity.
- Correlate additional logs.
- Escalate if suspicious activity is confirmed.

## Ticket Statuses
- New
- In Progress
- Escalated
- Pending
- Resolved
- Closed

## Reporting Rules
- Record facts rather than assumptions.
- Include timestamps and time zones.
- Preserve evidence.
- Mention tools and commands used.
- Clearly state uncertainty.
- Never claim an incident is confirmed without sufficient evidence.
