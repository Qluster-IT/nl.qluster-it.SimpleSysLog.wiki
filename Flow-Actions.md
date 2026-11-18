# Flow actions

[Home](Home) · [Flows](Flows) · [Triggers](Flow-Triggers) · Actions

Use Simple (Sys) Log actions in a Flow's **Then** section. Card labels may be
translated in Homey. Each card has its own reference:

| Card | Purpose |
| --- | --- |
| [Add Something to the Log](Flow-Actions-Input_log) | Write a message to the log. |
| [Add Something to the Simple Log](Flow-Actions-Input_group_log) | Write a message with optional group, severity and facility. |
| [Add Something to the Timeline and the Log](Flow-Actions-Input_logtimeline) | Write a message to the log and Timeline. |
| [Add Something to the Timeline and the Log (grouped)](Flow-Actions-Input_group_logtimeline) | Write to both with optional group, severity and facility. |
| [Add Something to the Timeline](Flow-Actions-Input_timeline) | Post a Timeline notification without a log entry. |
| [Get the (whole) log](Flow-Actions-get_log) | Return the entire log as a token. |
| [Get log export URL](Flow-Actions-get_log_export_url) | Prepare a complete export and return temporary local download addresses. |
| [Clear log data older then (Days)](Flow-Actions-Clear_log_Older) | Remove older daily log files. |
| [Clear the whole Log](Flow-Actions-Clear_log) | Delete all log entries. |

The device action has its own [Syslog client Flowcards](Syslog-client-Flowcards) index.

## Add entries

| Action | What it does |
| --- | --- |
| **Add Something to the Log** | Adds the message to the log. |
| **Add Something to the Simple Log** | Adds the message with an optional group, severity and facility. |
| **Add Something to the Timeline and the Log** | Adds the message to both the log and Homey's Timeline. |
| **Add Something to the Timeline** | Adds a Timeline notification without adding a log entry. |
| **Add Something to the Syslog** | Sends a message through a selected Syslog client device. |

The grouped Timeline-and-log action also includes optional group, severity and
facility fields. The group is stored as the entry's **App** value. When
**Show group in Timeline** is enabled in [app settings](App-Settings), it is
included in the Timeline message too.

The ungrouped actions only ask for a message. Use a grouped action when you
need to filter by group, severity or category later. See the full
[severity-level list](Severities) and [category list](Categories).

Message fields accept text and Flow tokens. BLL-coded expressions are supported
where the card indicates BLL support; BLL is not needed for ordinary text or
tokens. The **App/group** fields on grouped actions also support BLL. See
[BLL coding](BLL-Coding) for supported fields and examples.

## Clear entries

| Action | What it does |
| --- | --- |
| **Clear the whole Log** | Removes all existing log entries. |
| **Clear log data older than (Days)** | Removes entries older than the supplied number of days. |

Clearing the log is destructive. The age-based action requires at least
**1 day**, including values supplied by tokens. Zero, negative values, and
invalid numbers fail without deleting anything. Use **Clear the whole Log**
to delete everything.
After a full clear of the file-backed log, the app writes a confirmation entry, so the log may
immediately show one new row.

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
Use [App settings](App-Settings#export) to download a file directly, or
[Get log export URL](Flow-Actions-get_log_export_url) if an Advanced Flow
needs a local URL instead of file contents.

When saving a Flow export with BLL, match the receiving file action to the
selected format: pass plain CSV or JSON to **Save Text**, and use **Save
Base64** for a Base64 variant. The [forum export discussion](https://community.homey.app/t/app-pro-simple-sys-log-use-this-app-for-simple-sys-logging/77533/595)
specifically recommends **Save Text** for CSV.

For example, use the JSON format when a later Flow card needs to inspect or
transform the records. Use CSV or Excel (Base64) when passing the export to a
service that expects file contents; decode Base64 before treating it as a file.

## Archive the log to FTP

Follow the [FTP Client archive walkthrough](App-FTP-Client#archive-the-log-to-ftp).

## Send to a Syslog receiver

The Syslog client device adds the **Add Something to the Syslog** action.
Select the client device, enter a message, and optionally set a group, severity
and facility. The group is used as the Syslog application name for that
message; if it is empty, the device's configured application name is used.

This action sends the message to the external destination configured on the
device. The device's
**Log all Syslogs to the default Simple Log** setting can save a local copy.
See [Syslog client](Syslog-client) for destination settings and automatic
forwarding.
