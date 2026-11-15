# Get the (whole) log

[Home](Home) · [Flows](Flows) · [Actions](Flow-Actions)

Retrieve the complete log, not just the current settings-view page or filters.

## Arguments and output

Choose **Format**: JSON, JSON (base64), CSV, CSV (base64), or Excel (base64). The **Log** output token contains text or encoded file data. Base64 is an encoding, not encryption. Large logs can make this operation slow and consume memory. Full file exports need Better Logic Library; in limited mode only JSON of the temporary backlog is available.

## Example

For a reproducible daily Excel archive, follow [Archive the log to FTP](Flow-Actions#archive-the-log-to-ftp). Connect this card's **Log** token to the receiving card's **File** argument, and run a test before scheduling. Protect the file: it may contain private data.
