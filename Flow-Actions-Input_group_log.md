# Add Something to the Simple Log

[Home](Home) · [Flows](Flows) · [Actions](Flow-Actions)

Write a message to the local log with optional identifying details.

## Arguments and output

**Message** accepts text and Homey tokens. It can also use [BLL coding](BLL-Coding).
**App/group** is optional and appears in the log's **App** column; keep it at most 100 characters. **Severity** and **facility** are optional: see [levels](Severities) and [categories](Categories). Message and group support [BLL coding](BLL-Coding).
This action has no output tokens.

## Example

Use a door sensor's **opened** trigger. In Then, add this card: Message `Front door opened`, App/group `Entry`, Severity **Notice**, Facility **Device**. Save and open the door. In [App settings](App-Settings), filter App by `Entry` and check the new message and metadata.

![Illustration of an Entry group and Notice level in the log grid](images/door-event.svg)

*Illustration: the group is shown in the App column.*
