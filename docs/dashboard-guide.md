# Dashboard Guide

## Dashboard

The completed Splunk dashboard is named **SOC COMMAND CENTER**.

![SOC Command Center dashboard](../screenshots/soc-command-center.jpg)

The supplied screenshot shows the five documented sections. Visible values and labels in the image are evidence of the dashboard presentation, not permanent findings.

## Section A – Security Overview

| Panel | Purpose |
|---|---|
| Total Events | Total events returned from all configured source types in the selected time range |
| Failed Logons | Count of events matching the failed logon search |
| Privileged Logons | Count of events matching the privileged logon search |
| Blocked Connections | Count of firewall events classified as dropped or blocked |
| Active Detection Rules | Count of detection searches configured as active in the dashboard context |

The exact SPL and field names used for the submitted dashboard require verification.

## Section B – Security Activity

### Security Events Over Time

Displays the volume of Windows Security events over time. Use this panel to identify spikes and correlate them with authentication or firewall activity.

### Failed Login Activity

Displays failed logon activity based on the dashboard's Event 4625 search. Investigate the time range, host, account, and source context rather than treating a spike as malicious automatically.

### Network Traffic – Allowed vs Blocked

Shows allowed versus dropped traffic from firewall telemetry. The definition of allowed and blocked actions must be verified from parsed firewall fields.

## Section C – Network Threat Intelligence

### Top Source IPs – Blocked Traffic

Ranks source IP addresses with the highest blocked-connection counts.

### Blocked TCP Connections by Destination Port

Summarizes blocked TCP traffic by destination port. The label can show interesting services or frequently denied ports, but a blocked port alone does not prove compromise.

### Blocked Traffic by Protocol

Shows the proportion of blocked events by protocol. The supplied dashboard image showed TCP and UDP percentages. Protocol field extraction must be confirmed.

## Section D – Detection Execution Health

### Detection Alert Activity

The panel records selected scheduled-search executions, including search name, run status, run count, and timestamp as available.

The visible screenshot showed:

- `success` rows for Windows and firewall-related searches
- A `success` status on scheduler execution
- No event or evidence in the screenshot that proves a threat was detected

Do not display scheduler success as confirmed detection.

### Scheduled Search Execution Status

Use the scheduler and run history to validate:

- Search was enabled
- Schedule ran
- Execution completed
- Search returned expected data
- Alert action did or did not fire
- Results can be reconciled with raw events

## Section E – Recent Security Events

This panel lists recent Windows Security events. The screenshot shows that Event 4702 and related scheduled task context can be displayed. Any account, host, and task details must be independently verified.

## Dashboard Update Workflow

1. Verify source data is indexed.
2. Confirm field extraction.
3. Build the smallest useful search.
4. Test at an appropriate time range.
5. Create the visualization.
6. Add labels and units.
7. Confirm that failures or missing data are distinguishable.
8. Redact or hide sensitive values.
9. Document the panel in this repository.

## Analyst Checklist

- Is the selected time range clear?
- Does the panel count distinct events or activity correctly?
- Are totals and labels consistent?
- Is the source list complete?
- Is a scheduler status confused with a security finding?
- Is the panel backed by raw event evidence?
- Are usernames and private addresses hidden?
