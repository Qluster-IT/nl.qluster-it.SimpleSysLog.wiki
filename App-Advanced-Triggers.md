# Advanced Triggers integration

[Home](Home) · [Examples](Examples)

Simple (Sys) Log can optionally record the requests handled by an Advanced
Triggers receiver. The connection helps observe Flow order; it does not
measure actual speaker playback.

## Set up and test

1. Make [a first log entry](Getting-Started#add-your-first-log-entry) and
   [one Advanced Triggers receiver](https://github.com/Qluster-IT/nl.qluster-it.AdvancedTriggers/wiki/Getting-Started)
   work.
2. Follow [Log Advanced Triggers requests in order](Examples#log-advanced-triggers-requests-in-order).
3. Pass the receiver's **Text 1** token into the logging action's **Message**.
4. Use a recognizable group and compare the harmless A/B/C test messages.

![The actual logging action, shown on its own in a saved, disabled example](images/door-event-browser.png)

*The actual logging action, shown on its own in a saved, disabled example. Connect the Advanced Triggers side as described on this page; this card has not been run.*

The grid is newest-first, so read bottom-to-top for arrival order.
Queue behavior depends on Homey's reported Flow completion and firmware.
A log timestamp records when the logging action ran, not when sound ended.
