# Architecture

## Environment Overview

The lab is centered on a Splunk Enterprise server on Ubuntu Server. VMware hosts a Windows machine and a separate Kali Linux VM. The Windows Universal Forwarder sends Windows Security and System events to the Splunk receiver on TCP 9997.

```mermaid
flowchart TB
    subgraph VMware["VMware virtualization"]
        Win["Windows host<br/>Security + System event logs"]
        Kali["Kali Linux VM<br/>Separate testing environment"]
        FW["Windows Firewall<br/>Allowed and blocked traffic"]
    end

    UF["Splunk Universal Forwarder"]
    Ubuntu["Ubuntu Server"]
    Splunk["Splunk Enterprise"]
    Receiver["TCP receiving port 9997"]
    Index["Splunk index / indexed events"]
    Dash["SOC COMMAND CENTER dashboard"]
    Search["Scheduled detection searches"]

    Win --> UF
    FW --> Win
    Kali -. Testing / validation activity .-> Win
    UF -->|TCP 9997| Receiver
    Receiver --> Ubuntu
    Ubuntu --> Splunk
    Splunk --> Index
    Index --> Dash
    Index --> Search
```

## Components

| Component | Role | Confirmed status |
|---|---|---|
| Ubuntu Server | Hosts Splunk Enterprise | Confirmed |
| Splunk Enterprise | Centralized search, indexing, monitoring, and visualization | Confirmed |
| Windows host | Supplies Security and System event logs | Confirmed |
| Splunk Universal Forwarder | Forwards Windows events to Splunk | Confirmed |
| Windows Firewall | Supplies allowed/blocked network log events | Confirmed |
| Kali Linux | Separate VMware testing environment | Confirmed |
| VMware | Runs the lab virtual machines | Confirmed |

## Data Flow

1. Windows writes Security and System events to Windows event channels.
2. Splunk Universal Forwarder reads the configured event channels.
3. Forwarded events reach Splunk Enterprise through TCP 9997.
4. Splunk parses and indexes events according to the configured sourcetype/index.
5. Dashboard searches read the indexed events.
6. Scheduled searches update execution-health data and any configured detection outcomes.
7. Analysts review dashboard panels and recent events.

The network addresses shown publicly should be sanitized. The lab server IP was confirmed as `192.168.204.133`, but it is an internal address and should not be repeated in public exports or screenshots.

## Data Sources

| Source | Data | Dashboard use |
|---|---|---|
| Windows Security log | Authentication and security event records | Failed logons, privileged logons, recent events |
| Windows System log | System-level Windows records | Time-series, task and service-related investigation as confirmed |
| Windows Firewall log | Allowed and blocked network traffic | Protocol, destination port, source IP, and traffic activity |
| Scheduled search metadata | Run success, count, and timestamps | Detection execution health |

The exact firewall log source and field extraction method require verification.

## Trust Boundaries

- Windows event collection is trusted as the source telemetry, subject to host clock and forwarding health.
- Firewall logs represent the observed host or network behavior available to the lab; they do not alone prove intent.
- Kali Linux is a test VM and should not be assumed to be the origin of every alert.
- Dashboard totals are retrieval results for the selected time range, not automatically evidence of compromise.
- Scheduled-search success means the search ran, not that a threat was confirmed.

## Security and Privacy

- Remove real usernames and machine names from public artifacts.
- Redact private IP addresses.
- Do not store passwords or API tokens.
- Review screenshots before publication.
- Keep raw event exports out of version control unless approved and sanitized.

## Unverified Architecture Details

- Splunk Enterprise version
- Ubuntu Server version
- Windows version/build
- Universal Forwarder version
- Index and sourcetype names
- Firewall log source and field names
- VM network adapter and segmentation details
- Scheduled-search implementation and alert actions
