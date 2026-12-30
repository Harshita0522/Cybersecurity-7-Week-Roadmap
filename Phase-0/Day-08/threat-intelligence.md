# Threat Intelligence Fundamentals

## 1. What is Cyber Threat Intelligence?
Cyber Threat Intelligence (CTI) is information about existing or potential cyber threats that helps organizations detect, prevent and respond to attacks.

## 2. Types of Threat Intelligence
- Strategic: High-level threat trends and risks.
- Operational: Information about threat campaigns and attackers.
- Tactical: Attacker tactics, techniques and procedures.
- Technical: Indicators of compromise such as IPs, domains and hashes.

## 3. Indicators of Compromise (IOCs)
- IP addresses
- Domains
- URLs
- File hashes
- Suspicious file paths
- Registry keys
- Email addresses

An IOC is an investigation lead, not automatic proof of compromise.

## 4. TTPs
- Tactics: Why an attacker performs an action.
- Techniques: How an attacker achieves an objective.
- Procedures: Specific ways techniques are implemented.

## 5. Threat Intelligence Tools
- VirusTotal
- AbuseIPDB
- urlscan.io
- Shodan
- MITRE ATT&CK

## 6. Useful Commands

```bash
sha256sum filename.txt
nslookup example.com
whois example.com
curl -I https://example.com
```

## 7. SOC Relevance
SOC analysts use threat intelligence to investigate suspicious IPs, domains, URLs, hashes and attacker behaviour.

## 8. Security Precautions

Never upload confidential files, private logs or sensitive information to public intelligence platforms.
