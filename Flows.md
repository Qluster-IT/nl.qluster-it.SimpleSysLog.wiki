# Flows

[Home](Home) · [Getting started](Getting-Started)

Simple (Sys) Log provides Flow cards to add and retrieve log entries, send
messages to Homey's Timeline, and clear old or all entries.

Use a trigger card in a Flow's **When** section to react to a new log entry.
Use an action card in **Then** to write, export or clear entries. The app
currently provides these two card groups:

| Group | Use it to |
| --- | --- |
| [Triggers](Flow-Triggers) | Start a Flow when a log entry matching selected filters is created. |
| [Actions](Flow-Actions) | Add messages, write to the Timeline, send to a Syslog client, clear entries or retrieve the log. |

## Triggers

Start a Flow when a matching log entry is created. See
[Flow triggers](Flow-Triggers).

## Actions

Add messages, post to the Timeline, clear entries or retrieve the log as a
token. See [Flow actions](Flow-Actions).

For scripts that add or remove logging cards across multiple Flows, see
[Flow logging scripts](Flow-Logging-Scripts).
