# Troubleshooting

[Home](Home) · [Getting started](Getting-Started) · [App settings](App-Settings)

## Contents

- [Missing log entry](#a-flow-ran-but-i-cannot-see-an-entry) · [Trigger](#my-trigger-did-not-start) · [Timeline](#the-group-is-missing-from-the-timeline)
- [Settings and cleanup](#the-settings-screen-is-a-basic-log-view) · [Client](#a-syslog-client-cannot-send-a-message) · [Server](#the-syslog-server-does-not-receive-messages)
- [Dashboard](#the-dashboard-widget-has-no-matching-entries)
- [Android](#the-android-web-widget-is-blank-or-its-link-is-invalid)
- [Templates](#a-template-will-not-import-or-copy)
- [Downloads](#the-export-did-not-download)

## A Flow ran but I cannot see an entry

- Confirm that the action writes to the log. **Add Something to the Timeline**
  only posts a Timeline notification; it does not create a log entry.
- Check that the Flow is enabled and that the message contains the expected
  text or token values.
- Clear the filters in the settings grid. A group is shown in the **App**
  column, not as a separate group column.
- Use **Refresh Log** or enable **Auto refresh** if the view is not updating. Run the test again and confirm that its new row appears.

## My trigger did not start

**A log is generated** reacts to new entries only. It does not replay entries
that were already present when the Flow was created. Check that the trigger's
group, severity and facility filters match the values used by the action. Leave
optional filters empty while testing.

## The group is missing from the Timeline

The group appears in the log's **App** column when the grouped action is used.
To prefix it to the Timeline message, enable **Show group in Timeline** in
[app settings](App-Settings). This setting affects the grouped
Timeline-and-log action.

## A cleared log immediately shows an entry

After clearing the file-backed log, the app writes a confirmation entry. The existing entries are
removed; the new row confirms the clear action.

## The settings screen is a basic log view

The basic view uses the temporary backlog and does not display the full
file-based log after migration. Install BLL if you need the full grid, filters
and export settings; see
[App settings](App-Settings).

## A BLL expression appears literally

BLL-coded fields need Better Logic Library to be installed and available. Check
that the Flow or export field is marked `* BLL supported`.
Without BLL, expressions are left unchanged; ordinary text and Flow tokens
still work. See [BLL coding](BLL-Coding) for syntax and examples.

## Automatic cleanup did not happen immediately

Automatic retention is checked once a day, shortly after the storage day
changes, with a catch-up check at startup and when file storage becomes ready.
Expired daily files can remain until the next check. Set **Number of days to
keep the log** to a positive value, or leave it empty to turn automatic cleanup off.
The manual cleanup Flow action still runs immediately and requires at least
**1 day**. It rejects `0` without deleting anything. To remove everything,
use the separate **Clear the whole Log** action.

## A Syslog client cannot send a message

Check that the destination hostname or IP address and port are correct, that
the receiver is listening, and that both ends use the same TCP or UDP
transport. Confirm that the receiver accepts the selected RFC 3164 or RFC 5424
message format. See [Syslog client](Syslog-client).

## The Syslog server does not receive messages

Use the Homey's reachable LAN address and the configured port on the sending
device. The current server implementation listens over TCP; selecting UDP in
the device settings does not change its active transport. Ports below 1024 may
fail because the app may not have permission to bind them; try a port such as
1514 and configure the sender to match. Also check that received messages have
a recognizable Syslog header and hostname, and that **Log all received
Syslogs** is enabled if you expect them to appear in the local log.
See [Syslog server](Syslog-server) for receiver configuration details. Send a fresh test message and confirm it appears.

## Logs immediately after a restart are missing

Apps may need time to start. Add a short delay before the logging action in your startup Flow, run a controlled restart test, and increase it if needed. [RogerSt's community example](https://community.homey.app/t/homey-pro-restart-history/103742/10) used 30 seconds; your Homey may need a different delay.

## The dashboard widget has no matching entries

1. Verify that BLL is installed and running and a fresh test entry is in the
   full log grid. If the widget is still starting, let it finish loading.
2. Clear **Search**, **Level** and **Date**, set **Minimum severity** to
   **Debug**, and clear any facility, app/group or hostname restrictions.
3. If a custom design or theme was deleted, select **Default** for that
   setting. Return to the newest page or reopen the widget and check again.
   Search checks one loaded page at a time; it does not search older pages.

## The Android Web widget is blank or its link is invalid

Check that you pasted the whole address into a Homey **Web** widget, not a
second Simple Sys Log tile. A **Local link** needs the home network. Try a
fresh **Automatic link** if you also need remote access. If links were reset,
reload the source tile, copy a fresh address and replace it in every affected
Web widget. Confirm that a newly logged message appears. See the
[Android setup and link reset](Android-Web-Widget).

## A template will not import or copy

Copy the whole TWF and check that it is for **SimpleSysLog / LogViewer**.
Choose a new name if an item already uses the imported name. If the
forum post did not copy, try **Copy post and images** from an HTTPS
connection, or follow the manual-copy instructions shown in settings.
In the forum, use the rich-text editor to paste images. See
[Widget templates](Widget-Templates).

## The export did not download

Confirm that the full log grid works and Better Logic Library is running.
Check the browser's downloads and whether opening another tab was blocked.
Try again from the home network; for remote exports, check
[BLL's File Server settings](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary/wiki/App-Settings#file-server).
If the app reports skipped entries, inspect the downloaded file: it may be
usable but incomplete. If a **Local URL** or **Local (SSL) URL** from a Flow
no longer works, confirm you are on a network that can reach Homey and have
the Flow generate a fresh export. See [Get log export URL](Flow-Actions-get_log_export_url).
