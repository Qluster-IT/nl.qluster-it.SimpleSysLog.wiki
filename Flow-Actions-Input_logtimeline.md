# Add Something to the Timeline and the Log

[Home](Home) · [Flows](Flows) · [Actions](Flow-Actions)

Write the same message to the local log and Homey's Timeline.

## Arguments and output

**Message** accepts text and Homey tokens. It can also use [BLL coding](BLL-Coding).
This action has no output tokens. Timeline notification delivery depends on Homey; a failure is recorded in the log where possible.

## Example

Use a door sensor's **opened** trigger. In Then, add this card with Message `Front door opened`. Save and open the door. Check both the Timeline and [App settings](App-Settings). Choose the grouped version to add a group and metadata.

![Illustration comparing the app log and Timeline destinations](images/log-destinations.svg)

*Illustration: this card sends the plain message to both destinations.*
