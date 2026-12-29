# Splunk Fundamentals and SPL

## What is Splunk?
Splunk is a platform used to collect, index, search and analyze machine-generated data.
SOC teams use Splunk for security monitoring, log analysis and threat investigation.

## Main Components
- Forwarder: Sends machine data.
- Indexer: Processes and stores data.
- Search Head: Provides search and analysis.
- Deployment Server: Manages forwarder configurations.
- Universal Forwarder: Lightweight data collection agent.

## What is SPL?
Search Processing Language (SPL) is used to search and analyze data in Splunk.

## Important SPL Commands

| Command | Purpose |
|---|---|
| search | Search events |
| table | Display selected fields |
| fields | Keep or remove fields |
| stats | Calculate statistics |
| sort | Sort results |
| dedup | Remove duplicates |
| top | Find common values |
| timechart | Analyze activity over time |
| where | Filter results |
| eval | Create calculated fields |
| rex | Extract fields |

## SPL Examples

Search all events:

    index=main

Search failed logins:

    index=main action=failure

Display selected fields:

    index=main action=failure
    | table _time username src_ip action

Count failed logins:

    index=main action=failure
    | stats count

Count by username:

    index=main action=failure
    | stats count by username

Find common source IPs:

    index=main action=failure
    | top src_ip

Analyze failures over time:

    index=main action=failure
    | timechart count

## Important Splunk Fields
- index: Location where events are stored.
- sourcetype: Describes event format.
- source: Origin of data.
- host: Machine generating events.
- _time: Event timestamp.
- _raw: Original event data.

## SOC Relevance
Splunk enables SOC analysts to search logs, investigate authentication events, identify suspicious IP addresses and analyze security incidents.

Note: SPL searches depend on the actual index names and available field names.
