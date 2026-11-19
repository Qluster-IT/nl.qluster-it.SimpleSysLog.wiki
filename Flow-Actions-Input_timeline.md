# Add Something to the Timeline

[Home](Home) · [Flows](Flows) · [Actions](Flow-Actions)

Post a Homey Timeline notification without writing the message to the log or generating a log trigger.

## Arguments and output

**Message** accepts text and Homey tokens. It can also use [BLL coding](BLL-Coding).
This action has no output tokens. If creating the notification fails, the app attempts to log the error.

## Example

Use a door sensor's **opened** trigger. In Then, enter `Front door opened` on this card. Save and open the door: check Homey's Timeline, not the log, for the message.

![Simple (Sys) Log Flow card example: Example](images/log-destinations-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*
