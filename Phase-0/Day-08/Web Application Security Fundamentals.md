# Web Application Security Fundamentals

## 1. Web Application Architecture
A web application commonly includes:
- Client/browser
- Web server
- Database
- APIs

## 2. HTTP and HTTPS
HTTP communicates between clients and servers.
HTTPS uses TLS to protect communication in transit.
Common ports:
- HTTP: 80
- HTTPS: 443

## 3. HTTP Methods
- GET
- POST
- PUT
- PATCH
- DELETE
- HEAD

## 4. HTTP Status Codes
- 200: OK
- 201: Created
- 301: Moved Permanently
- 302: Found
- 400: Bad Request
- 401: Unauthorized
- 403: Forbidden
- 404: Not Found
- 429: Too Many Requests
- 500: Internal Server Error
- 502: Bad Gateway
- 503: Service Unavailable

## 5. OWASP Top 10 (2025)
1. Broken Access Control
2. Security Misconfiguration
3. Software Supply Chain Failures
4. Cryptographic Failures
5. Injection
6. Insecure Design
7. Authentication Failures
8. Software or Data Integrity Failures
9. Security Logging and Alerting Failures
10. Mishandling of Exceptional Conditions

## 6. Common Web Attacks
- SQL Injection
- Cross-Site Scripting (XSS)
- Cross-Site Request Forgery (CSRF)
- Broken Access Control
- Directory Traversal

## 7. Burp Suite
Burp Suite is a web application security testing platform.
Important components:
- Proxy
- Repeater
- Intruder
- Decoder
- Comparer
- HTTP History

## 8. Useful Commands

```bash
curl -I https://example.com
curl -i https://example.com
curl -s -o /dev/null -w "%{http_code}\n" https://example.com
openssl s_client -connect example.com:443 -servername example.com
nslookup example.com
```

## 9. SOC Relevance
SOC analysts investigate suspicious HTTP requests, repeated login failures, unusual status codes, suspicious parameters and web application alerts.
Use authorized environments for security testing.
