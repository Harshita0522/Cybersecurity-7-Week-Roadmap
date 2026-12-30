# Integrated Cybersecurity Investigation Lab

## 1. Investigation Scenario
A SOC receives an alert about suspicious website activity.
The analyst investigates using OSINT, threat intelligence, network reconnaissance, web security and digital forensics.

## 2. Domain Intelligence

```bash
whois example.com
dig example.com
dig example.com MX
dig example.com NS
```

## 3. Website Security Inspection

```bash
curl -I https://example.com
curl -s -o /dev/null -w "%{http_code}\n" https://example.com
```

Inspect TLS:

```bash
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```

## 4. Network Reconnaissance

```bash
ip addr
ip route
sudo ss -tulnp
nmap 127.0.0.1
```

## 5. Threat Intelligence Platforms
- VirusTotal
- AbuseIPDB
- urlscan.io
- MITRE ATT&CK

Use public test indicators and authorized investigation data.

## 6. Web Log Investigation

```bash
grep -E '" [45][0-9][0-9]$' ~/web-investigation.log
awk '{print $1}' ~/web-investigation.log | sort | uniq -c
awk '{print $NF}' ~/web-investigation.log | sort | uniq -c
```

## 7. Authentication Investigation

```bash
sudo journalctl -u ssh --since "24 hours ago"
```

## 8. Evidence Integrity

```bash
echo "Sample investigation evidence" > ~/evidence.txt
sha256sum ~/evidence.txt
```

## 9. Incident Investigation Workflow
1. Identify the affected asset.
2. Collect domain and threat intelligence.
3. Inspect website responses and certificates.
4. Investigate network exposure.
5. Review authentication and web logs.
6. Preserve relevant evidence.
7. Correlate events.
8. Assess impact.
9. Document findings.
10. Escalate confirmed incidents.

## 10. Final Report
Document:
- Incident ID
- Incident type
- Affected asset
- Evidence collected
- Investigation observations
- Potential impact
- Recommended actions
- Conclusion

## 11. Important Precautions
- Use authorized systems.
- Do not expose confidential information.
- Preserve evidence.
- Verify findings.
- Do not classify suspicious activity as a confirmed incident without sufficient evidence.
