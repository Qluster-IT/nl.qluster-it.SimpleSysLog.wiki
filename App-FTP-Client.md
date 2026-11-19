# FTP Client integration

[Home](Home) · [Flow actions](Flow-Actions)

FTP Client can optionally save a complete log export to a server. Simple
(Sys) Log creates the export, while FTP Client writes the supplied file.

## Archive the log to FTP

This follows the [community export example](https://community.homey.app/t/70876/110).
Verify [a first log entry](Getting-Started#add-your-first-log-entry) and
[FTP Client's first file transfer](https://github.com/Qluster-IT/nl.qluster-it.FtpClient/wiki/Getting-Started#verify-your-first-file-transfer).
Keep Better Logic Library running for the file-backed export.

> **Warning:** Saving to an existing name can replace that file. Use a new
> test name and protect the destination, because logs can contain private data.

1. Add a manual start to an Advanced Flow, followed by
   [Get the (whole) log](Flow-Actions-get_log) with **Excel (base64)**.
2. On success, connect FTP Client's
   [Save File from base64](https://github.com/Qluster-IT/nl.qluster-it.FtpClient/wiki/Flow-Actions-Save-File-from-base64).
   Pass the **Log** token into **File** without encoding it again.
3. Select the destination and an unused name such as `log-test.xlsx`. Add an
   error notification for an export or upload failure. Save and test.
4. Download the file from the destination and confirm it opens and contains
   your test entry. Only then add a schedule such as once a day.

![Simple (Sys) Log Flow card example: Archive the log to FTP](images/ftp-archive-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*

For CSV or JSON choose the corresponding **(base64)** format and match the
extension. Each run exports the whole log, not just what changed. For separate
daily copies, use a varying name such as `log-{[date('yyyy-MM-dd')]}.xlsx`
and plan how to clean up old copies. A day-only name still repeats on the same day.

Next: [check other export options](Flow-Actions#retrieve-the-log).
