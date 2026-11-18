# Flows

[Home](Home) · [Getting started](Getting-Started)

Find every available card below. Labels may be translated in Homey.

## App flowcards

<a id="triggers"></a>
### Triggers

[Trigger index](Flow-Triggers)

| Card | Purpose |
| --- | --- |
| [A log is generated](Flow-Triggers-Log_generated) | Start a Flow for a new matching log entry. |

<a id="actions"></a>
### Actions

[Action index](Flow-Actions)

| Card | Purpose |
| --- | --- |
| [Add Something to the Log](Flow-Actions-Input_log) | Write a message to the log. |
| [Add Something to the Simple Log](Flow-Actions-Input_group_log) | Write a message with optional group, severity and facility. |
| [Add Something to the Timeline and the Log](Flow-Actions-Input_logtimeline) | Write a message to the log and Timeline. |
| [Add Something to the Timeline and the Log (grouped)](Flow-Actions-Input_group_logtimeline) | Write to both with optional group, severity and facility. |
| [Add Something to the Timeline](Flow-Actions-Input_timeline) | Post a Timeline notification without a log entry. |
| [Get the (whole) log](Flow-Actions-get_log) | Return the entire log as a token. |
| [Get log export URL](Flow-Actions-get_log_export_url) | Return HTTP and HTTPS addresses for a temporary local export. |
| [Clear log data older then (Days)](Flow-Actions-Clear_log_Older) | Remove older daily log files. |
| [Clear the whole Log](Flow-Actions-Clear_log) | Delete all log entries. |

## Device flowcards

### Syslog client

[Syslog client Flowcards](Syslog-client-Flowcards)

#### Actions

[Device action index](Syslog-client-Flowcards-Actions)

| Card | Purpose |
| --- | --- |
| [Add Something to the Syslog](Syslog-client-Flowcards-Actions-syslogclient_log) | Send a message through the selected client. |

The [Syslog server](Syslog-server) has no device Flowcards.

## Related guides and examples

- [First log and notification example](Getting-Started)
- [Flow examples](Examples)
- [Archive a log to FTP](App-FTP-Client#archive-the-log-to-ftp)
- [BLL coding](BLL-Coding)
- [API](API)
- [Flow logging scripts](Flow-Logging-Scripts)
