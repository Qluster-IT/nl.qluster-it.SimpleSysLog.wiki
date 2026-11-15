# FTP Client integration

[Home](Home) · [Flow actions](Flow-Actions)

FTP Client can optionally save a complete log export to a server. Simple
(Sys) Log creates the export, while FTP Client writes the supplied file.

## Set up and test

1. Verify [a first log entry](Getting-Started#add-your-first-log-entry) and
   [FTP Client's file-transfer test](https://github.com/Qluster-IT/nl.qluster-it.FtpClient/wiki/Getting-Started#verify-your-first-file-transfer).
2. Follow [Archive the log to FTP](Flow-Actions#archive-the-log-to-ftp).
3. Choose a base64 export and pass **Log** to **Save File from base64**'s
   **File** field after export succeeds.
4. Match the filename extension to the format, then download and inspect it.

Do not encode base64 data again. Test manually before scheduling; fixed
filenames replace earlier files and varying names need retention rules.
Log exports can contain private information, so protect the destination.
