# Detection Rules

This document describes the detection use cases shown in the SOC Command Center. These are analytical hypotheses and example searches, not confirmed detections.

## Detection Principles

- Search on confirmed source types and field names.
- State the selected time range and threshold.
- Distinguish search execution from threat outcome.
- Preserve raw event evidence.
- Document false positives and tuning decisions.
- Use alert actions only after reviewing operational noise.

## 1. Possible Network Reconnaissance / Port Scanning

**Purpose:** Identify hosts generating connections to many destination ports or repeated denied connection activity.

**Evidence required:**

- Firewall records with source IP, destination IP, destination port, action, and protocol
- A documented test window or known baseline
- Threshold based on observed traffic

**Example search:**

```spl
index=<firewall-index> (action="DROP" OR action="BLOCK")
| stats dc(dest_port) AS unique_ports values(dest_port) AS ports count AS blocked_count
  by src_ip dest_ip
| where unique_ports >= 10
| sort - unique_ports
```

The threshold `10` is illustrative and requires tuning.

**Analyst actions:**

1. Verify source and destination role.
2. Review the time distribution.
3. Compare against the baseline.
4. Check whether the activity matches authorized testing.
5. Escalate only with supporting evidence.

## 2. Repeated Firewall Blocked Connections

**Purpose:** Surface repeated denied connections that may indicate scanning or unwanted outbound/inbound communication.

**Example search:**

```spl
index=<firewall-index> (action="DROP" OR action="BLOCK")
| stats count earliest(_time) AS first_seen latest(_time) AS last_seen
  by src_ip dest_ip dest_port transport
| sort - count
```

**Validation:**

- Confirm `action`, `src_ip`, `dest_ip`, `dest_port`, and `transport`.
- Exclude or classify approved test traffic.
- Establish a documented minimum count and time window.

## 3. Possible Password Spraying

**Purpose:** Detect a pattern of failed authentication across multiple accounts or repeated failures from one source.

**Example search:**

```spl
index=<windows-index> sourcetype="WinEventLog:Security" EventCode=4625
| bin _time span=15m
| stats dc(Account_Name) AS unique_accounts count AS failures
  by _time host
| where failures >= 10 AND unique_accounts >= 5
| sort - _time
```

The account field and threshold require verification. Windows Event 4625 commonly represents an account failed to log on, but field extraction and applicable environment must be confirmed.

**Analyst actions:**

- Compare account patterns.
- Identify source workstation or IP if available.
- Check successful logons after failures.
- Investigate active incident context.
- Document false-positive sources.

## 4. Privileged Logon Monitoring

**Purpose:** Provide visibility into privileged or special-logon activity.

**Example search:**

```spl
index=<windows-index> sourcetype="WinEventLog:Security" EventCode=4672
| stats count by _time host Account_Name
| sort - _time
```

Event 4672 commonly represents special privileges assigned to a new logon. The lab configuration and account context must be verified.

**Analyst actions:**

- Identify the account and host.
- Determine whether the logon is expected.
- Confirm account and privilege context.
- Review adjacent Security events.

## 5. Scheduled Task Creation Monitoring

**Purpose:** Surface Windows scheduled task creation for investigation.

**Note:** No evidence in the supplied materials confirms the exact event source or field extraction used for scheduled task creation. The search below is a starting point for a Windows environment and must be validated.

**Possible verification source:**

```spl
index=<windows-index>
| search "Task Scheduler" OR "A scheduled task was created" OR "Scheduled Task"
| table _time host sourcetype EventCode Message
| sort - _time
```

Do not claim that a specific Event ID is part of this implementation without confirming the environment.

## Detection Execution Health

The dashboard's detection activity panel represents scheduler runs and execution status. A row marked `success` means the scheduled search completed successfully. It does not prove an alert fired or a threat was confirmed.

## Required Detection Fields

| Purpose | Example fields | Verification status |
|---|---|---|
| Windows event code | `EventCode` | Likely field shown in dashboard; exact extraction requires verification |
| Account | `Account_Name` | Displayed in screenshot |
| Host | `host` | Displayed in screenshot |
| Firewall action | `action` | Requires verification |
| Firewall source | `src_ip` | Requires verification |
| Firewall destination | `dest_ip` | Requires verification |
| Destination port | `dest_port` | Requires verification |
| Protocol | `transport` or `Protocol` | Requires verification |

## Suggested Rule Documentation

For every rule implemented operationally, record:

- Rule name and owner
- Data source
- Search
- Time range
- Threshold
- Expected false positives
- Severity
- Evidence needed to close or escalate
- First/last test date
- Known limitations
