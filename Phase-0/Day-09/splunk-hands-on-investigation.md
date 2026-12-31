# Splunk Hands-on Investigation

## Objective
Learn basic SIEM searches and log investigation using Splunk Search Processing Language (SPL).

## Basic SPL Queries

```spl
index=*
index=* | head 20
index=* | stats count by host
index=* | stats count by sourcetype
index=* | table _time host source sourcetype
```

## Failed Login Investigation

```spl
index=windows EventCode=4625
| stats count by TargetUserName, IpAddress
| sort - count
```

## Important Concepts
- Index: Stores searchable events.
- Sourcetype: Identifies the type of data.
- Host: System that generated the event.
- Fields: Structured information extracted from logs.
- SPL: Search Processing Language.

## SOC Relevance
Splunk helps analysts search logs, investigate alerts, identify suspicious activity and correlate security events.

## Important Note
Search results depend on available indexes, ingested logs and permissions.
