# App settings

[Home](Home) · [Getting started](Getting-Started) · [Flow actions](Flow-Actions)

Open Simple (Sys) Log's settings in Homey to review the log. With the full
interface, entries appear in a grid with these columns:

| Column | Contents |
| --- | --- |
| Timestamp | When the entry was recorded |
| Message | The logged text |
| App | The group name, when one was supplied |
| Severity | The entry's severity |
| Facility | The entry's facility |
| Hostname | The hostname, when one was supplied |

The grid opens with the newest entries first. Use the column filters to narrow
the displayed entries by timestamp, message, app/group, severity, facility or
hostname. The grid menu includes manual refresh, an auto-refresh toggle, and
options to save the column layout. New entries can appear automatically while
auto-refresh is enabled.

## Export

Use the grid menu to download the complete log as **Excel**, **CSV** or **JSON**.
The export is not limited to the rows currently visible after filtering.

The settings view lets you configure the filenames for each format. The Excel
option **Include UTC in Excel** adds an ISO timestamp in UTC alongside the
local timestamp. BLL-coded filenames are optional; plain filenames work too.

## Retention and Timeline

In the settings panel:

- **Number of days to keep the log** removes older entries automatically.
  Leave the field empty to disable automatic cleanup. Cleanup is checked
  periodically.
- **Show group in Timeline** prefixes the group to messages created by the
  grouped Timeline-and-log action.
- **Debug** is intended for developer diagnostics and can use a lot of memory.
  Leave it off unless requested by support.

Save settings after changing these options.

## Using settings without BLL

Better Logic Library is optional. If its settings assets are unavailable, the
app retains a simpler log view with basic display controls, refresh, CSV and
clear-log actions. The full grid, filters and export settings are available
when the BLL-provided interface assets are present; ordinary Flow logging does
not require BLL.
