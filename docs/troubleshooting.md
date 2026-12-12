# Troubleshooting

## Universal Forwarder is Not Sending Data

1. Verify the forwarder service is running.
2. Confirm the receiver address and port.
3. Confirm TCP 9997 is listening.
4. Review forwarder and Splunk internal logs.
5. Restart the forwarder only after configuration is reviewed.
6. Search for the Windows host in Splunk.

```spl
index=_internal sourcetype=splunkd host=<forwarder-host>
| table _time host log_level component message
| sort - _time
```

Replace `host=<forwarder-host>` with the verified host after reviewing sanitized host values.

## Events Are Missing

- Verify the Windows event channel is enabled.
- Confirm `WinEventLog:Security` and `WinEventLog:System` inputs.
- Check Windows event log size and retention.
- Confirm host clock synchronization.
- Verify index and source type routing.
- Check forwarding volume and backpressure.

## TCP 9997 Connection Fails

```bash
ss -ltnp | grep 9997
```

Check:

- Ubuntu firewall rules
- VMware network configuration
- Server IP address
- Receiver configuration
- Forwarder receiver settings

Do not expose credentials or private network details in public documentation.

## Firewall Events Are Missing or Undefined

- Confirm the Windows Firewall log path.
- Confirm the file is being monitored.
- Confirm the source type and field extraction.
- Verify allowed and blocked values.
- Check whether Windows is writing records in the expected format.
- Search for the firewall source by host and source.

```spl
index=<firewall-index> earliest=-24h
| stats count by sourcetype host source
| sort - count
```

## Dashboard Panels Show No Data

1. Test the base search without the dashboard filter.
2. Confirm the selected global time range.
3. Verify the index name.
4. Verify the sourcetype.
5. Verify field names.
6. Confirm event timestamps.
7. Search for the host name.

```spl
index=* earliest=-24h host=<verified-host>
| stats count by index sourcetype
| sort - count
```

## Incorrect Counts

- Confirm whether the search counts events or distinct objects.
- Check duplicate sources.
- Check the time range.
- Check filters and macros.
- Check action values for allowed, blocked, or dropped events.
- Review the latest raw event.

## Scheduled Search Runs but Alerts Do Nothing

- Verify that the schedule is enabled.
- Confirm the search has results.
- Confirm alert condition and threshold.
- Confirm alert action configuration.
- Review scheduler internal logs.
- Verify execution time and search time range.

## Privileged or Failed Logon Results Look Wrong

- Confirm the EventCode.
- Confirm the account field extraction.
- Check for duplicates.
- Review host and source context.
- Use raw event fields rather than assumptions.
- Document the known baseline and false positives.

## Sensitive Data in a Screenshot

Remove or replace:

- Account names
- Host names
- Private IP addresses
- Machine IDs
- Tokens
- Passwords
- Domain information

Do not commit the original private screenshot if it contains unsanitized data.
