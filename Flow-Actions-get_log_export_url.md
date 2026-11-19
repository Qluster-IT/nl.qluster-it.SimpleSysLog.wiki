# Get log export URL

[Home](Home) · [Flows](Flows) · [Actions](Flow-Actions)

Use this **Advanced Flow** action when a later card needs a download address
rather than the file contents. It runs on local Homey and requires Better
Logic Library (BLL) to be running with log storage and its file-download service
available. It exports the whole log, regardless of app settings or widget filters.

## Argument and output

Choose **CSV**, **Excel**, or **JSON**. The filename comes from
[General → Exports](App-Settings#export).

| Output token | Value |
| --- | --- |
| **Local URL** | HTTP download address using Homey's local IP address. |
| **Local (SSL) URL** | HTTPS download address for the same file. Use it when the consumer needs HTTPS. |

Both tokens are text. Both are temporary **local-network** addresses; the HTTPS
token is not a cloud link. Neither is an [Android widget address](Android-Web-Widget).
The card succeeds only after the file is uploaded to BLL. Generation or upload
failures follow the Advanced Flow error path. If unreadable entries were
skipped, the app records the count in diagnostics; the URL can still succeed.

## Example: hand a local CSV link to the next card

> **Privacy:** Anyone who can reach the address may be able to download the
> file. Do not write either token to the log or post it publicly.

1. Make a [test log entry](Getting-Started#add-your-first-log-entry) and
   check that BLL is running.
2. In an Advanced Flow, connect a manual start to **Get log export URL** and
   choose **CSV**.
3. Connect the success output to a private Homey notification action. Insert
   **Local (SSL) URL** from the export card into the notification message.
   Connect the error output to a separate, generic failure notice with no URL.
4. Save and run the test Flow. On the home network, open the URL promptly
   in a browser and confirm the CSV contains your test entry. For a permanent
   archive, save the file itself, not just its URL.

![Simple (Sys) Log Flow card example: Example: hand a local CSV link to the next card](images/export-url-flow-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*

For file contents instead, use [Get the (whole) log](Flow-Actions-get_log).
For a manual download, use [App settings](App-Settings#export).
