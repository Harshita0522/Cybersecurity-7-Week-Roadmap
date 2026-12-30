# Digital Forensics and Evidence Collection

## 1. Digital Forensics
Digital forensics is the identification, preservation, collection, examination, analysis and reporting of digital evidence.

## 2. Types of Digital Forensics
- Computer forensics
- Network forensics
- Memory forensics
- Mobile forensics
- Cloud forensics
- Email forensics

## 3. Investigation Process
1. Identification
2. Preservation
3. Collection
4. Examination
5. Analysis
6. Reporting

## 4. Chain of Custody
Chain of custody documents who collected, accessed, transferred and handled evidence.
Important information:
- Evidence ID
- Evidence description
- Collection date and time
- Collector identity
- Evidence hash
- Transfer history
- Storage location

## 5. Digital Forensics Tools
- Autopsy
- Volatility
- FTK Imager
- Wireshark

## 6. Linux Forensic Artifacts
- /var/log/auth.log
- /var/log/syslog
- /var/log/kern.log
- /var/log/wtmp
- /var/log/btmp
- Shell history files

## 7. Windows Forensic Artifacts
- Security Event Logs
- Prefetch
- Registry
- Amcache
- Scheduled Tasks
- Browser history
- PowerShell logs

## 8. Linux Evidence Collection Commands

```bash
hostname
whoami
date -u
last -n 10
sudo lastb -n 10
sudo journalctl -u ssh -n 30
ps aux
sudo ss -tupna
```

## 9. File Integrity and Metadata

```bash
mkdir -p ~/forensics-lab
echo "Sample forensic evidence" > ~/forensics-lab/evidence.txt
sha256sum ~/forensics-lab/evidence.txt
stat ~/forensics-lab/evidence.txt
```

## 10. SOC Relevance
Digital forensics helps analysts reconstruct incidents, preserve evidence, identify suspicious activity and prepare investigation reports.
Always preserve original evidence and analyze verified copies using approved procedures.
