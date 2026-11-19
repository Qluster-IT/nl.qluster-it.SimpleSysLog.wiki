# Add Something to the Timeline and the Log

[Home](Home) · [Flows](Flows) · [Actions](Flow-Actions)

Write the same message to the local log and Homey's Timeline.

## Arguments and output

**Message** accepts text and Homey tokens. It can also use [BLL coding](BLL-Coding).
This action has no output tokens. Timeline notification delivery depends on Homey; a failure is recorded in the log where possible.

## Example

Use a door sensor's **opened** trigger. In Then, add this card with Message `Front door opened`. Save and open the door. Check both the Timeline and [App settings](App-Settings). Choose the grouped version to add a group and metadata.

![Simple (Sys) Log Flow card example: Example](images/log-destinations-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*
