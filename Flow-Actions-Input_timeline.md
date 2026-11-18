# Add Something to the Timeline

[Home](Home) · [Flows](Flows) · [Actions](Flow-Actions)

Post a Homey Timeline notification without writing the message to the log or generating a log trigger.

## Arguments and output

**Message** accepts text and Homey tokens. It can also use [BLL coding](BLL-Coding).
This action has no output tokens. If creating the notification fails, the app attempts to log the error.

## Example

Use a door sensor's **opened** trigger. In Then, enter `Front door opened` on this card. Save and open the door: check Homey's Timeline, not the log, for the message.

![Illustration identifying which cards write to the Timeline and which write to the app log](images/log-destinations.svg)

*Illustration: Timeline only sends the message to the Timeline, not the app log.*
