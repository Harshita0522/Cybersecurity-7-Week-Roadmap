# SIEM Architecture and Log Management

## SIEM Architecture
A SIEM platform collects, processes, stores and analyzes security logs.

### Main Components
1. Log Sources
2. Log Collection
3. Parsing
4. Normalization
5. Enrichment
6. Indexing and Storage
7. Correlation and Detection
8. Alerting and Reporting

## Log Sources
- Windows systems
- Linux servers
- Firewalls
- Routers
- IDS/IPS
- DNS servers
- Proxy servers
- Endpoint Detection and Response (EDR)
- Cloud platforms

## Log Collection Methods

### Agent
Software installed on endpoints to collect logs.

### Forwarder
Transfers collected logs to a central platform.

### Syslog
A common protocol for transmitting system and network logs.

### API
Retrieves information from applications and cloud services.

### Agentless Collection
Collects logs without installing a dedicated agent on every source.

Common Syslog ports:
- UDP/TCP 514
- TLS 6514
Actual configurations vary.

## Log Processing

### Parsing
Extracting useful fields from raw log messages.

### Normalization
Converting different log formats into a consistent structure.

### Enrichment
Adding contextual information such as asset details and threat intelligence.

### Indexing
Organizing data for efficient searching and retrieval.

## Timestamp Management
Accurate timestamps and synchronized clocks are essential for event correlation. NTP helps synchronize system clocks.

## Important Differences
- Collection: Bringing logs together.
- Parsing: Extracting fields.
- Normalization: Standardizing fields.
- Enrichment: Adding context.
- Correlation: Connecting events.
- Alerting: Notifying analysts.

## SOC Relevance
SIEM architecture allows analysts to investigate events from multiple systems through a centralized platform.
