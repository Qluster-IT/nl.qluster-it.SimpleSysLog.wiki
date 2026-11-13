# Flow triggers

[Home](Home) · [Flows](Flows) · Triggers · [Actions](Flow-Actions)

## A log is generated

The **A log is generated** trigger starts a Flow when a new log entry is added.
Use its optional filters to react only to entries with a matching group,
severity or facility. Leave a filter empty to accept any value for that field.

Group matching uses the same text as the group supplied by the logging action.
Choose the same severity and facility values on both sides. These are exact
filters, not wildcard patterns. If an entry has no value for a filtered field,
it will not match that filter.

See [Severity levels](Severities) and [Categories](Categories) for the
available labels and numeric values.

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

The `severity`, `facility`, `group` and `hostname` tokens can be empty when the
entry was created without that metadata. Use `severityId` or `facilityId` when
a later card needs the numeric value rather than the displayed name.

For example, use the trigger's severity filter to start a notification Flow for
**Error** entries, then include the `log` token in the notification message.
