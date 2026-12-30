# Web Security Practical Investigation

## 1. Web Security Testing Workflow
1. Identify the application.
2. Inspect HTTP requests and responses.
3. Identify potential weaknesses.
4. Validate findings in an authorized lab.
5. Document evidence.
6. Recommend remediation.
7. Retest.

## 2. HTTP Inspection Commands

```bash
curl -I https://example.com
curl -IL https://example.com
curl -v https://example.com
curl -s -o /dev/null -w "%{http_code}\n" https://example.com
```

## 3. Important Security Headers
- Content-Security-Policy
- X-Content-Type-Options
- Strict-Transport-Security
- X-Frame-Options
- Referrer-Policy
- Permissions-Policy

## 4. Web Attack Indicators
- SQL Injection: Suspicious database-related input.
- XSS: Suspicious script content.
- Brute force: Repeated login failures.
- Directory Traversal: Suspicious file path patterns.
- CSRF: Unexpected state-changing requests.
- Scanning: Large numbers of requests to different endpoints.

## 5. Sample Log Investigation

```bash
grep -E '" [45][0-9][0-9] ' web-access.log
awk '{print $9}' web-access.log | sort | uniq -c
awk '{print $1}' web-access.log | sort | uniq -c
grep '/login' web-access.log
```

## 6. SOC Investigation
1. Identify suspicious source IPs.
2. Review authentication activity.
3. Check repeated failures.
4. Correlate web server and WAF logs.
5. Determine whether activity is malicious.
6. Document and escalate findings.

## 7. Authorized Training
PortSwigger Web Security Academy provides practical web security labs.

https://portswigger.net/web-security

## 8. Safety
Never test production websites without authorization or modify evidence during investigations.
