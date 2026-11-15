# Syslog devices

[Home](Home) · [Getting started](Getting-Started) · [Flow actions](Flow-Actions)

Simple (Sys) Log includes two Syslog device types. Each has a dedicated guide:

| Device | Direction | Purpose |
| --- | --- | --- |
| [Syslog client](Syslog-client) | Homey to another system | Send Flow messages and, optionally, selected Homey log entries to an external Syslog receiver. |
| [Syslog server](Syslog-server) | Another system to Homey | Listen for Syslog messages and add received entries to the Simple (Sys) Log. |

![Direction of incoming and outgoing Syslog messages](images/syslog-directions.svg)

*Illustration: the client sends out; the server receives into Homey.*

Next: configure the [client](Syslog-client) or [server](Syslog-server), then send a test message.
