# Simple (Sys) Log manual

Simple (Sys) Log gives Homey Flows a persistent logbook for messages and events.
Add entries from a Flow, optionally show them in Homey's Timeline, then review,
filter and export the log from the app settings.

| I want to… | Start here |
| --- | --- |
| Add my first message to the log | [Getting started](Getting-Started) |
| Choose an action for logging, Timeline entries, cleanup or export | [Flow actions](Flow-Actions) |
| Start a Flow when a matching log entry is added | [Flow triggers](Flow-Triggers) |
| Review, filter, export or retain log entries | [App settings](App-Settings) |
| Read or write log entries from a script or another app | [API reference](API) |

## What can I do?

- Add messages to a persistent log from a Flow.
- Group entries and attach severity and facility values.
- Add a message to the log, Homey's Timeline, or both.
- Start another Flow when a log entry is generated.
- Review entries in the app settings, including new entries as they arrive.
- Export the complete log as CSV, Excel or JSON.
- Clear the complete log or remove older entries.

## Before you start

Install Simple (Sys) Log on Homey. Create and enable a Flow with one of the
app's logging actions; see [Getting started](Getting-Started).

Better Logic Library (BLL) is optional for basic logging. Without its settings
assets, the app still provides a simpler log view and basic controls. Installing
BLL enables the full settings interface and BLL-coded text fields. You can use
ordinary text and Homey Flow tokens without making BLL a prerequisite.

> Flow card names may be translated in Homey and can vary between app versions.
