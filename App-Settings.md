# App settings

[Home](Home) · [Getting started](Getting-Started) · [Flow actions](Flow-Actions)

In Homey, open **Apps**, select **Simple (Sys) Log**, and open its settings.
With Better Logic Library (BLL) installed, this opens the full log grid.
From the grid menu, choose **Settings**. Use **General** for retention,
Timeline, exports and the Android link reset; use **Widgets** for the
[widget designer](Widget-Designer). Use the book icon to return to the log.

## Contents

- [Filter the view](#filter-the-view)
- [Refresh and display](#refresh-and-display)
- [Export](#export)
- [Retention and Timeline](#retention-and-timeline)
- [Widgets and Android links](#widgets-and-android-links)
- [Without BLL](#using-settings-without-bll)

The full log grid has these columns:

| Column | Contents |
| --- | --- |
| Timestamp | When the entry was recorded |
| Message | The logged text |
| App | The group name, when one was supplied |
| Severity | The entry's severity |
| Facility | The entry's facility |
| Hostname | The hostname, when one was supplied |

The grid opens with the newest entries first and shows 50 entries per page by
default. Choose 10, 15, 20, 25, 50, 75, 100 or 250 entries per page. Resize or
move columns to suit the screen, or use a column menu to hide a column. The
grid menu's **Save columns** option stores column visibility, order and filter
state for the next visit. Column widths return to their default size.

### Filter the view

- **Timestamp:** choose a start date, an end date, or both. The end date is included.
- **Message and App:** enter part of the text. For example, enter `Entry` in
  **App** to find entries written under the Entry group. The Hostname column
  is visible, but its filter is not passed to the log query; use the
  [widget's Hostname filter](Log-Viewer#widget-settings) or an
  [API query](API#query-the-log) when hostname filtering is essential.
- **Severity and Facility:** choose a value from the dropdown.

Text matching is case-insensitive and finds partial matches.

Filters narrow the displayed page; they do not delete or change log entries.
Clear a filter to show entries that it was hiding.

![Illustration of the settings grid filters and menu routes](images/settings-grid.svg)

*Illustration: use column filters to narrow the grid; use its menu to reach General or Widgets settings.*

### Refresh and display

The grid menu offers **Refresh Log**, **Auto refresh**, and **Show hints**.
Auto-refresh is enabled by default and adds new entries as they arrive. Turn it
off when you prefer to refresh manually. **Show hints** reopens the overlay
with basic grid and orientation guidance. The rotate icon turns the view by 90
degrees for a different screen orientation.

## Export

Choose **Export as Excel**, **Export as CSV** or **Export as JSON** in the
grid menu. Wait for the browser to open the temporary download. The export
uses the whole log, not the current filters or page. Open the file and verify
your entries before relying on it as a backup.

The export columns include timestamp, severity, facility, app/group and message.
JSON and CSV carry the full log data; Excel presents the fields in columns. The
option **Include UTC in Excel** adds an ISO timestamp in UTC alongside the
local timestamp; it is off by default. Some facility names are not mapped by the export, even though the grid offers them.

Under **Settings → General → Exports**, set the filename for each format and
select **Save**. Defaults use `Logs_{[date('yyyy-MM-dd_HH-mm-ss')]}` plus
`.xlsx`, `.csv`, or `.json`. Plain filenames also work; see [BLL coding](BLL-Coding)
for an example that inserts the date and time.

The full settings interface uses Better Logic Library's file-download service
to deliver exported files. The [community topic](https://community.homey.app/t/app-pro-simple-sys-log-use-this-app-for-simple-sys-logging/77533)
notes that remote downloads do not require opening a port on your router. The
app does not show a success message or a manual-link button. It shows a popup
on failure, or a warning with the number of unreadable entries skipped after a
successful upload. If the file did not open, see [export troubleshooting](Troubleshooting#the-export-did-not-download).
If a later Flow card needs a download address rather than file contents, use
[Get log export URL](Flow-Actions-get_log_export_url).

![Illustration contrasting a filtered grid with an export of the whole log](images/settings-export.svg)

*Illustration: visible rows and exported rows are separate; an export isn't limited to the grid's filters.*

## Retention and Timeline

Under **Settings → General**, change these options and choose **Save**:

- **Number of days to keep the log** removes older entries automatically.
  Leave the field empty to disable automatic cleanup. Cleanup runs once a day,
  shortly after the storage day changes, and catches up when the app starts.
  Once file storage is ready, it also checks any existing daily files.
  File-based retention keeps today and the configured number of preceding
  calendar days, deleting older daily log files and their indexes together.
  It does not promise an exact rolling number of hours.
- **Show group in Timeline** is on by default and prefixes the group to messages created by the
  grouped Timeline-and-log action.

A full clear of the file-backed log writes a confirmation entry. Age-based
cleanup can also add a note when it removes old logbooks. See
[Flow actions](Flow-Actions) for manual cleanup.

![Illustration comparing an empty retention field with a seven-day setting](images/settings-retention.svg)

*Illustration: leave the field empty to disable automatic cleanup, or enter a number and save. Seven keeps today and seven earlier calendar days.*

## Widgets and Android links

- **Widgets** opens the [designer](Widget-Designer) and its
  [template tools](Widget-Templates). Their **Save** is separate from General settings.
- **General → Android links** contains **Reset Android links**. The reset
  takes effect after confirmation, without saving General settings. It
  invalidates every Android link from this Homey. Follow the
  [reset and replacement steps](Android-Web-Widget#reset-signed-links).

![Android links settings showing the Reset Android links button and a warning that all existing links stop working](images/android-link-settings.png)

*Light-mode Homey Pro screenshot: **Reset Android links** invalidates every existing Android log-viewer link from this Homey. Copy fresh links from your widgets afterward.*

## Using settings without BLL

Better Logic Library is optional. If its settings assets are unavailable, the
app retains a simpler log view with display controls, refresh, a basic CSV
view and a clear-log action. The full grid, designer and file exports are available
when the BLL-provided interface assets are present. Ordinary Flow logging does
not require BLL. The basic view reads the temporary backlog; it is not the full
file-based log viewer after migration. Before full file storage is ready, the
app keeps a temporary settings backlog of at most 2,000 entries, dropping the
oldest when full. When full storage initializes it migrates the backlog to
daily files. Empty retention means no automatic age limit for those files:
watch available storage and keep external backups if needed.

Next: [try a Flow](Getting-Started#add-your-first-log-entry),
[add the dashboard viewer](Log-Viewer#add-the-widget), or [troubleshoot](Troubleshooting).
