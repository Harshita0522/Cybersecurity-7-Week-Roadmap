# Wireshark Network Investigation

## Objective
Understand packet capture and network traffic analysis.

## Traffic Generation

```bash
ping -c 4 google.com
nslookup google.com
curl -I https://google.com
```

## Wireshark Display Filters

| Filter | Purpose |
|---|---|
| dns | DNS traffic |
| tcp | TCP packets |
| udp | UDP packets |
| icmp | ICMP traffic |
| tls | TLS traffic |
| http | HTTP traffic |
| tcp.flags.syn == 1 | TCP SYN packets |
| dns.flags.rcode != 0 | DNS error responses |

## Packet Investigation
Inspect:
- Source and destination IP.
- Source and destination ports.
- DNS query names.
- TCP flags.
- Protocol information.

## SOC Relevance
Wireshark helps investigate suspicious DNS requests, unusual connections, scanning activity and potential malware communication.

## Evidence
Save packet captures in PCAP or PCAPNG format.

Note: HTTPS payloads are generally encrypted.
