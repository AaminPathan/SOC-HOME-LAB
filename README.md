# SOC Command Center

**Security Monitoring & Threat Detection Home Lab**

[![Platform](https://img.shields.io/badge/Platform-Splunk-blue)](https://www.splunk.com/)
[![Virtualization](https://img.shields.io/badge/Virtualization-VMware-orange)](https://www.vmware.com/)
[![Lab](https://img.shields.io/badge/Type-Security%20Home%20Lab-green)](#)

SOC Command Center is a practical security operations lab built around Splunk Enterprise, Windows event logs, Windows Firewall telemetry, and a separate Kali Linux testing VM. It demonstrates centralized ingestion, security event analysis, dashboard development, and detection search execution.

> **Evidence status:** The screenshot and implementation notes confirm the dashboard, Windows Security and System ingestion, Windows Firewall blocked-connection telemetry, and the listed detection use cases. Splunk version, OS build versions, exact firewall field names, AD/Sysmon deployment, and validated detection outcomes require verification.

## Dashboard Preview

![SOC Command Center dashboard](screenshots/soc-command-center.jpg)

The completed dashboard is named **SOC COMMAND CENTER**. Private host names, account names, and source IP values in the submitted screenshot have been redacted.

## Architecture

```mermaid
flowchart LR
    W[Windows Host] -->|Splunk Universal Forwarder| S(Splunk Enterprise<br/>192.168.204.133:9997)
    WF[Windows Firewall] -->|Firewall log source| W
    K[Kali Linux] -. Separate testing VM .-> W
    S --> D[SOC Command Center<br/>Searches and dashboards]
    S --> A[Detection execution health]

    subgraph VMWARE[VMware Lab]
        W
        K
        WF
    end

    subgraph SPLUNK[Ubuntu Server]
        S
    end
```

For a detailed component and data-flow view, see [Architecture](docs/architecture.md).

## Technology Stack

| Area | Technology | Evidence |
|---|---|---|
| Log platform | Splunk Enterprise | Confirmed |
| Server OS | Ubuntu Server | Confirmed |
| Endpoint source | Windows | Confirmed |
| Log collection | Splunk Universal Forwarder | Confirmed |
| Receiving port | TCP 9997 | Confirmed |
| Windows logs | Security and System event logs | Confirmed |
| Network source | Windows Firewall | Confirmed |
| Testing environment | Kali Linux | Separate VM confirmed |
| Virtualization | VMware | Confirmed |
| Dashboard | SOC Command Center | Confirmed |

## Project Objectives

- Centralize Windows and firewall telemetry in Splunk.
- Separate collection health from confirmed threat detection.
- Build dashboard panels for security overview and network activity.
- Develop testable searches for authentication, privilege, firewall, and task creation use cases.
- Practice analyst workflow: validate source data, investigate events, assess execution status, and document findings.

## Implemented Features

| Feature | Status | Notes |
|---|---|---|
| Splunk Enterprise on Ubuntu | Implemented | Exact version requires verification |
| TCP 9997 receiver | Implemented | Confirmed configuration |
| Windows Universal Forwarder | Implemented | Windows Security/System forwarding confirmed |
| Windows Security ingestion | Implemented | Evidence shown in dashboard |
| Windows System ingestion | Implemented | Confirmed implementation detail |
| Windows Firewall telemetry | Implemented | Blocked and allowed traffic panels shown |
| SOC COMMAND CENTER dashboard | Implemented | Dashboard screenshot supplied |
| Kali Linux test VM | Implemented | Configuration details require verification |
| Scheduled detection searches | Partially verified | Execution status displayed; confirmed detections not documented |

## Detection Use Cases

| Use case | Purpose | Detection perspective |
|---|---|---|
| Possible network reconnaissance / port scanning | Identify unusual destination-port activity or repeated blocked connections | Analytical hypothesis; validate source/destination patterns |
| Repeated Windows Firewall blocked connections | Review recurring denied network connections | Activity detection; frequency thresholds require tuning |
| Possible password spraying | Look for failed authentication across users or repeated failures | Correlation opportunity; authentication evidence must be verified |
| Privileged logon monitoring | Identify privileged or elevated authentication activity | Investigate Windows Event IDs and account context |
| Scheduled task creation | Identify creation or modification of Windows scheduled tasks | Requires validated task/System event source and correlation |

No detection in this repository should be described as confirmed malicious until evidence has been reviewed.

## Installation and Configuration Overview

1. Deploy Ubuntu Server and install Splunk Enterprise.
2. Enable a receiving port on TCP 9997.
3. Install Splunk Universal Forwarder on the Windows source host.
4. Configure monitored Windows event log channels.
5. Verify Security and System events appear in Splunk.
6. Configure the Windows Firewall log source available in the lab.
7. Create indexes or source types consistently, or verify existing index names.
8. Create the dashboard panels and scheduled searches.

Exact installation commands and configuration fields are documented in [Lab Setup](docs/lab-setup.md). Replace every example with values confirmed in the environment.

## Sample SPL Queries

The following queries are starting points only. Field names and source types must match the installed configuration.

### Recent Windows Security Events

```spl
index=<windows-index> sourcetype="WinEventLog:Security"
| sort - _time
| table _time host EventCode Account_Name Message
```

### Failed Logons

```spl
index=<windows-index> sourcetype="WinEventLog:Security" (EventCode=4625 OR 4625)
| stats count by host, Account_Name
| sort - count
```

### Privileged Logon Activity

```spl
index=<windows-index> sourcetype="WinEventLog:Security" EventCode=4672
| stats count by _time host Account_Name
| sort - _time
```

### Windows Firewall Blocked Connections

```spl
index=<firewall-index>
| search action="DROP" OR action="BLOCK"
| stats count by src_ip dest_ip dest_port transport
| sort - count
```

> `index`, `sourcetype`, firewall field names, and EventCode mappings must be verified before operational use.

## Repository Navigation

- [Architecture](docs/architecture.md)
- [Lab Setup](docs/lab-setup.md)
- [Detection Rules](docs/detection-rules.md)
- [Dashboard Guide](docs/dashboard-guide.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Screenshots](screenshots/)

## Learning Outcomes

- Centralized security telemetry collection
- Windows event and firewall log analysis
- Splunk search and visualization design
- Scheduled search execution monitoring
- Detection hypothesis development and validation
- SOC workflow documentation
- Privacy-conscious cybersecurity portfolio presentation

## Verification Checklist

- [ ] Confirm exact Ubuntu and Splunk Enterprise versions.
- [ ] Confirm Windows OS/build and Universal Forwarder version.
- [ ] Confirm the Windows and Splunk index/sourcetype configuration.
- [ ] Confirm the firewall log location and parsed field names.
- [ ] Confirm Event ID mappings used by every dashboard panel.
- [ ] Confirm each scheduled search, schedule, and alert action.
- [ ] Replace example IP addresses and hostnames with sanitized values.
- [ ] Add approved screenshots for architecture and individual dashboard panels.
- [ ] Document one investigation where actual evidence supports a finding.
