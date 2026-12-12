# Lab Setup

This guide separates confirmed configuration from details that require evidence before implementation.

## Confirmed Components

| Component | Confirmed setting |
|---|---|
| Hypervisor | VMware |
| Splunk server OS | Ubuntu Server |
| Splunk server | Splunk Enterprise |
| Server address | Private lab address: `192.168.204.133` |
| Receiver port | TCP 9997 |
| Windows source | Security and System event logs |
| Forwarder | Splunk Universal Forwarder |
| Firewall source | Windows Firewall logs |
| Testing VM | Kali Linux, separate VM |

## 1. Ubuntu and Splunk Enterprise

1. Deploy an Ubuntu Server VM in VMware.
2. Install Splunk Enterprise using the vendor package and process appropriate to the verified version.
3. Start Splunk and complete the initial configuration.
4. Configure the HTTP management interface and administrator credentials according to the local security policy.
5. Enable receiving on TCP 9997.
6. Confirm that the receiver listens on the expected lab interface.

Do not publish passwords or usernames. Use environment-specific placeholders such as `SPLUNK_ADMIN`.

Verification example:

```bash
sudo ss -ltnp | grep 9997
```

The exact package filename and version must be recorded separately.

## 2. Configure the Splunk Receiver

Configure the Splunk server to receive forwarded data on TCP 9997.

General Splunk CLI shape:

```bash
sudo /opt/splunk/bin/splunk enable listen 9997
sudo /opt/splunk/bin/splunk restart
```

> Confirm the local configuration before running CLI commands. The command location can vary with installation.

## 3. Windows Universal Forwarder

1. Install Splunk Universal Forwarder on the Windows VM.
2. Configure the deployment server or direct receiver connection.
3. Set the receiver address to the private Splunk server address.
4. Set the receiver port to `9997`.
5. Configure monitored Windows event log channels.
6. Restart the forwarder service.
7. Confirm host, source, and sourcetype in Splunk.

No personal account or machine name should appear in the public repository.

### Windows Event Inputs

The confirmed forwarded channels are:

- `WinEventLog:Security`
- `WinEventLog:System`

An example `inputs.conf` format should only be published after the exact forwarder configuration is exported and sanitized:

```ini
[WinEventLog://Security]
disabled = 0

[WinEventLog://System]
disabled = 0
```

The setting `index` and any channel selection must be replaced with verified values.

## 4. Windows Firewall Logs

Configure Windows Firewall logging on the Windows host and forward the resulting log file with Splunk Universal Forwarder.

Before publishing configuration:

- Record the log file path used.
- Determine whether the file is `.log` text or another format.
- Confirm source type and field extraction.
- Verify which fields represent source IP, destination IP, destination port, action, and protocol.
- Confirm whether allowed and blocked events are in the same source.

Example monitoring template:

```ini
[monitor://<verified-firewall-log-path>]
disabled = 0
sourcetype = <verified-sourcetype>
index = <verified-index>
```

Do not assume field names such as `src_ip`, `dest_ip`, or `dest_port` until extraction is verified.

## 5. Kali Linux

The Kali Linux VM was configured as a separate VMware environment. Additional details—including VM network mode, tools used, and test scope—require verification.

For lab safety:

- Use only authorized hosts and lab networks.
- Document test intent and time window.
- Avoid public internet testing from the lab.
- Treat reconnaissance or blocked connection searches as hypotheses unless a test is documented.

## 6. Verification in Splunk

```spl
index=* earliest=-24h
| stats count by index sourcetype host
| sort - count
```

Confirm:

- Windows Security events appear.
- Windows System events appear.
- Firewall events appear.
- Forwarded events have a known host name.
- Event timestamps are reasonable.
- No duplicate sources are unexpectedly indexed.

## 7. Dashboard

Build or import the **SOC COMMAND CENTER** dashboard after source names are confirmed.

The visible sections are:

- Security Overview
- Security Activity
- Network Threat Intelligence
- Detection Execution Health
- Recent Security Events

See [Dashboard Guide](dashboard-guide.md).

## Verification Checklist

- [ ] Ubuntu Server version recorded
- [ ] Splunk Enterprise version recorded
- [ ] Windows OS/build recorded
- [ ] Forwarder version recorded
- [ ] Receiver interface and TCP 9997 confirmed
- [ ] Security and System inputs confirmed
- [ ] Firewall log path confirmed
- [ ] Firewall field extraction confirmed
- [ ] Index names confirmed
- [ ] Sourcetype names confirmed
- [ ] Kali Linux network mode recorded
- [ ] Scheduled searches and alert actions exported without secrets
