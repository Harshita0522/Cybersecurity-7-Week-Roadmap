# Nmap and tcpdump Practical Investigation

## Objective
Learn network scanning and packet capture.

## Nmap
Nmap identifies hosts, open ports and running services.

### Commands

```bash
nmap --version
nmap 127.0.0.1
nmap -p 22,80,443 127.0.0.1
nmap -sV 127.0.0.1
```

### Port States
- Open: A service is listening.
- Closed: No service is listening.
- Filtered: Filtering prevents a clear determination.

## tcpdump
tcpdump captures network packets from the command line.

### Commands

```bash
sudo tcpdump -D
sudo tcpdump -i any -c 20
sudo tcpdump -i any icmp
sudo tcpdump -i any port 53
sudo tcpdump -i any -w day9-capture.pcap
```

## SOC Relevance
- Identify unexpected services.
- Investigate suspicious connections.
- Capture network evidence.
- Analyse DNS and ICMP traffic.

## Security Precaution
Only scan systems and networks for which you have explicit authorisation.
