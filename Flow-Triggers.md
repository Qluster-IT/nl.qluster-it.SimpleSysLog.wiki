# Flow triggers

[Home](Home) · [Flow actions](Flow-Actions) · [Getting started](Getting-Started)

## A log is generated

The **A log is generated** trigger starts a Flow when a new log entry is added.
Use its optional filters to react only to entries with a matching group,
severity or facility. Leave a filter empty to accept any value for that field.

The trigger provides these tokens:

| Token | Meaning |
| --- | --- |
| `log` | Message text |
| `group` | Group name, if supplied |
| `severity` | Severity name |
| `severityId` | Numeric severity value |
| `facility` | Facility name |
| `facilityId` | Numeric facility value |
| `hostname` | Hostname, if supplied |
| `timestamp` | Entry time as a Unix timestamp in milliseconds |
| `source` | Source label, if supplied |

For example, use the trigger's severity filter to start a notification Flow for
**Error** entries, then include the `log` token in the notification message.
