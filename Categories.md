# Categories

[Home](Home) · [Flows](Flows) · [Severity levels](Severities)

The **Category** field in Flow cards is the Syslog **facility**. It classifies
the source of a message and is separate from the **group/App** label.

| Value | Category shown in Flow cards |
| --- | --- |
| 0 | Kernel |
| 1 | User |
| 2 | Mail |
| 3 | System |
| 4 | Authorization |
| 5 | Syslog |
| 6 | LPR |
| 7 | News |
| 8 | UUCP |
| 9 | Cron |
| 10 | Daemon (`Deamon` in the English Flow card) |
| 11 | FTP |
| 12 | NTP |
| 13 | Security |
| 14 | Console |
| 15 | Clock |
| 16 | Flow |
| 17 | Device |
| 18 | App |
| 19 | Scene |
| 20 | Trigger |
| 21 | Condition |
| 22 | Action |
| 23 | Variable |

Values `16`–`23` are Syslog's `Local0`–`Local7` facilities on the wire. Simple
(Sys) Log labels them with these Homey-oriented categories.

The grouped log actions offer all 24 values. The **A log is generated** trigger
and the Syslog client device action currently offer values `0`–`22`; they do
not offer **Variable** (`23`). For numeric values and severity levels, see the
[API reference](API) and [Severity levels](Severities).
