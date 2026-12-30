# OSINT Fundamentals

## 1. What is OSINT?
Open Source Intelligence (OSINT) is the collection and analysis of publicly available information for intelligence and investigations.

## 2. OSINT Sources
- Search engines
- Public websites
- Social media
- DNS records
- WHOIS information
- Certificate transparency records
- Public repositories
- Public databases

## 3. Types of OSINT

- Passive OSINT: Collecting publicly available information without directly interacting with the target systems.
- Active OSINT: Direct interaction with authorized target systems or services to collect information.

## 4. OSINT Investigation Process
1. Planning
2. Collection
3. Processing
4. Analysis
5. Verification
6. Reporting

## 5. Important OSINT Tools
- Maltego
- theHarvester
- SpiderFoot
- Google Search Operators
- crt.sh
- Shodan
- VirusTotal

## 6. Google Search Operators

```text
site:example.com cybersecurity
filetype:pdf
intitle:security
inurl:login
```

## 7. DNS and Domain Investigation

```bash
dig example.com
dig example.com MX
dig example.com NS
dig example.com TXT
whois example.com
```

## 8. OSINT and SOC
OSINT helps analysts gather external information that can support threat intelligence and incident investigations.

## 9. Ethical Considerations
- Use publicly available and authorized information.
- Do not access private accounts.
- Do not collect or expose sensitive personal information.
- Verify findings before reporting them.
- Follow applicable laws and policies.
