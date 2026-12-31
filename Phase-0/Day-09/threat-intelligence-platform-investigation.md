# Threat Intelligence Platform Investigation

## Objective
Learn to investigate suspicious IP addresses, domains, URLs and file hashes.

## VirusTotal
Website: https://www.virustotal.com/

Uses:
- File hash analysis.
- IP reputation checks.
- Domain investigation.
- URL analysis.
- Security vendor detection results.

## AbuseIPDB
Website: https://www.abuseipdb.com/

Uses:
- IP reputation investigation.
- Abuse confidence score.
- Historical abuse reports.
- Report timestamps and network information.

## Investigation Workflow
1. Extract an IOC from a security alert.
2. Search the indicator in VirusTotal.
3. Check IP reputation in AbuseIPDB.
4. Review detection results and historical information.
5. Correlate findings with internal logs.
6. Document evidence.

## Important Precautions
- Reputation scores are not proof of malicious activity.
- Consider false positives.
- Do not upload confidential files to public platforms.
- Verify findings using multiple sources.

## SOC Relevance
Threat intelligence helps analysts enrich alerts and prioritise suspicious indicators.
