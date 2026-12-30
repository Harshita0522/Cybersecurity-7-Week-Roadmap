# Network Reconnaissance and Enumeration

## 1. Reconnaissance
Reconnaissance is the process of gathering information about a target before a security assessment.

### Types

- Passive reconnaissance
- Active reconnaissance

## 2. Footprinting
Footprinting builds an information profile of a target, including domains, IP addresses, network ranges and technologies.

## 3. Enumeration
Enumeration identifies detailed information about discovered systems and services.
Examples:
- Open ports
- Running services
- Service versions
- Hostnames
- Network shares

## 4. Nmap
Nmap is a network discovery and security auditing tool.

### Commands

```bash
nmap --version
nmap 127.0.0.1
nmap -p 22,80,443 127.0.0.1
nmap -sV 127.0.0.1
sudo nmap -O 127.0.0.1
nmap -p- 127.0.0.1
```

## 5. Port States
- Open
- Closed
- Filtered
- Unfiltered
- Open|Filtered
- Closed|Filtered

## 6. Other Tools
- Wireshark: Network packet analysis.
- tcpdump: Command-line packet capture.
- Netcat: Network connectivity testing.
- OpenSSL: Cryptography and TLS inspection.

## 7. Network Inspection

```bash
ip addr
ip route
sudo ss -tulnp
sudo tcpdump -i any -c 20
```

## 8. SOC Relevance
Network reconnaissance helps SOC analysts identify exposed services, unexpected listening ports and potentially suspicious network activity.

Only scan systems that you own or are explicitly authorized to assess.
