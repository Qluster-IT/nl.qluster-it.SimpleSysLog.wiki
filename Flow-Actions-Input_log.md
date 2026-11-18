# Add Something to the Log

[Home](Home) · [Flows](Flows) · [Actions](Flow-Actions)

Write one message to the local log, without a group, severity or facility.

## Arguments and output

**Message** accepts text and Homey tokens. It can also use [BLL coding](BLL-Coding).
This action has no output tokens.

## Example

Create a Flow with a door sensor's **opened** trigger. In Then, add this card and enter `Front door opened`. Save, open the door and look for the text in [App settings](App-Settings). Use the grouped action if you want to filter by group.

![Illustration of a trigger and an ungrouped log action](images/first-log.svg)

*Illustration: your message is written to app settings without needing additional arguments.*
