# Flow actions

[Home](Home) · [Getting started](Getting-Started) · [Flow triggers](Flow-Triggers)

Use Simple (Sys) Log actions in a Flow's **Then** section. Card labels may be
translated in Homey.

## Add entries

| Action | What it does |
| --- | --- |
| **Add Something to the Log** | Adds the message to the log. |
| **Add Something to the Simple Log** | Adds the message with an optional group, severity and facility. |
| **Add Something to the Timeline and the Log** | Adds the message to both the log and Homey's Timeline. |
| **Add Something to the Timeline** | Adds a Timeline notification without adding a log entry. |

The grouped Timeline-and-log action also includes optional group, severity and
facility fields. The group is stored as the entry's **App** value. When
**Show group in Timeline** is enabled in [app settings](App-Settings), it is
included in the Timeline message too.

Message fields accept text and Flow tokens. BLL-coded expressions are supported
where the card indicates BLL support; BLL is not needed for ordinary text or
tokens.

## Clear entries

| Action | What it does |
| --- | --- |
| **Clear the whole Log** | Removes all existing log entries. |
| **Clear log data older than (Days)** | Removes entries older than the supplied number of days. |

Clearing the log is destructive. For the age-based action, use a positive
number of days; a value of `0` is treated like clearing the whole log.

## Retrieve the log

**Get the (whole) Log** returns a string in its **Log** token. Select one of
these formats:

| Format | Token content |
| --- | --- |
| JSON | JSON text |
| JSON (base64) | JSON text encoded as Base64 |
| CSV | CSV text |
| CSV (base64) | CSV text encoded as Base64 |
| Excel (base64) | Excel workbook encoded as Base64 |

Base64 is an encoding for transporting data, not encryption. The action returns
the complete log; it does not apply the current filters in the settings view.
Use [App settings](App-Settings) to download a file directly.
