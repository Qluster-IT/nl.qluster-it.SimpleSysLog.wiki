# Flow examples

[Home](Home) · [Getting started](Getting-Started) · [Flows](Flows)

## Choose an example

| What you want to do | Start here |
| --- | --- |
| Record a door opening | [First door-event example](Getting-Started#example-record-a-door-event) |
| Add the current time to a message | [Use BLL text below](#log-a-message-with-the-current-time) |
| Follow queued Advanced Triggers requests | [Sequential logging below](#log-advanced-triggers-requests-in-order) |
| Save a complete log to an FTP server | [FTP archive walkthrough](App-FTP-Client#archive-the-log-to-ftp) |
| Download a fresh CSV using a Flow token | [Export URL example](Flow-Actions-get_log_export_url#example-hand-a-local-csv-link-to-the-next-card) |
| Log from HomeyScript | [HomeyScript integration](App-HomeyScript) |

## Log a message with the current time

Install BLL and make [your first log entry](Getting-Started#add-your-first-log-entry)
work first. In the **Message** field of a logging action, enter:

```text
Door opened at {[date("HH:mm")]}.
```

Run the Flow and check the entry in [app settings](App-Settings). It should
contain the time when the action ran, rather than the expression. Use the
door sensor's trigger for a real door-event Flow; running the action by hand
only tests the message. See [BLL coding](BLL-Coding) for all supported fields.

![Simple (Sys) Log Flow card example: Expression format](images/bll-time-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*

## Log Advanced Triggers requests in order

Use Simple (Sys) Log to see which messages an Advanced Triggers Sequential
receiver handles. This adapts the developer's
[community example](https://community.homey.app/t/68981/22) to current cards.

### Before you start

Install Simple (Sys) Log and
[Advanced Triggers](https://homey.app/a/nl.qluster-it.AdvancedTriggers/).
You need Advanced Flow and a working [log view](App-Settings). Use harmless
test messages rather than private information.

### Set up and test

1. Create a receiving Advanced Flow. Add Advanced Triggers **This Flowcard
   started**, choosing **1 text, 1 number, 1 yes/no**. Enter and select the name
   `demo-queue`, and set **Execution** to **Sequential**. Save the Flow.
2. Connect the receiver to Simple Log's
   [Add Something to the Simple Log](Flow-Actions-Input_group_log) action.
   Insert the **receiver's Text 1** token into **Message** and set **App/group**
   to `Queue test`. Leave severity and facility empty.
3. Make three manually started test branches or Flows, each with Advanced
   Triggers **Start Flowcard**, again using **1 text, 1 number, 1 yes/no**.
   Select `demo-queue` as **Triggername**, leave **Tag** empty, and set
   **Wait to Finish** off. Set **Text 1** to `A`, `B`, and `C` respectively.
   Save the Flows and connect error paths to a visible notification.
4. Run A, then B, then C normally, with a small gap so the requests actually
   arrive in that order. In [App settings](App-Settings), filter **App** by
   `Queue test`. The receiver's log messages should be A, B and C in arrival
   order; the grid shows newest first, so read it from bottom to top.

![The actual logging action, shown on its own in a saved, disabled example](images/door-event-browser.png)

*The actual logging action, shown on its own in a saved, disabled example. Connect the Advanced Triggers side as described on this page; this card has not been run.*

Sequential waits for the receiving Flow's completion as reported by Homey's
Flow engine. Engine and firmware behavior matters: test on your own Homey if
requests overlap or appear out of order. This small test shows observed order;
it does not by itself prove how overlapping requests are queued. Log timestamps show **when the log
action ran**, not when a physical speaker finished playing. A speaker action
may report completion while sound is still playing; these entries cannot prove
the announcements finished in order.

Next: [check a missing entry](Troubleshooting#a-flow-ran-but-i-cannot-see-an-entry)
or [explore the other Flow cards](Flows).
