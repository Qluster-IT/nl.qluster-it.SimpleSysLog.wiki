# Clear the whole Log

[Home](Home) · [Flows](Flows) · [Actions](Flow-Actions)

Remove all existing local log entries.

## Arguments and output

There are no arguments or output tokens. In file mode the app writes a fresh confirmation entry afterward; external copies and Timeline notifications are not deleted.

## Example

> **Warning:** this permanently deletes the local log. Export anything you need first.

Create a test Flow with this action, save it and run it once. Open [App settings](App-Settings): the old entries are gone and a new confirmation may be visible.

![Simple (Sys) Log Flow card example: Example](images/log-cleanup-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*
