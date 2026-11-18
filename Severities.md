# Severity levels

[Home](Home) · [Flows](Flows) · [Categories](Categories)

Severity describes how urgent a log message is. The numeric value follows the
Syslog severity order: **0 is most urgent; 7 is least urgent**.

| Value | Flow-card label | Meaning |
| --- | --- | --- |
| 0 | Emergency | The system is unusable. |
| 1 | Alert | Immediate action is required. |
| 2 | Critical | A critical condition needs attention. |
| 3 | Error | An error condition occurred. |
| 4 | Warning | A warning condition occurred. |
| 5 | Notice | A normal but significant condition occurred. |
| 6 | Info | Informational message. |
| 7 | Debug | Diagnostic detail. |

Severity is optional in log actions. The **A log is generated** Flow trigger
can filter for an exact severity. The Syslog client can instead forward the
selected severity and less urgent levels. For example, a Warning threshold
includes Warning, Notice, Info and Debug. See [Syslog client](Syslog-client)
for its forwarding settings.

The [dashboard viewer](Log-Viewer#filter-and-search) works differently:
its **Minimum severity** includes the selected level and more urgent levels,
while **Level** lets you select exact levels and overrides that default.

The API and Flow tokens may provide severity as either a numeric ID or a
display name. See the [API reference](API).
