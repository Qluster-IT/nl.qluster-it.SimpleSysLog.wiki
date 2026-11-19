# HomeyScript integration

[Home](Home) · [API](API)

HomeyScript can optionally add or read log entries through Homey's app API.
Normal Flow logging does not need HomeyScript.

## Set up and test

1. Install [HomeyScript](https://homey.app/a/com.athom.homeyscript/) and verify
   [one normal log entry](Getting-Started#add-your-first-log-entry).
2. Follow [Calling from HomeyScript](API#calling-from-homeyscript).
3. Start with a read, then add one harmless message using the provided example.
4. Check the entry in [app settings](App-Settings).

![The actual HomeyScript setup screen on the test Homey](images/homeyscript-log-browser.png)

*The actual HomeyScript setup screen on the test Homey. Install HomeyScript before using the code on this page; no script was installed or run for this capture.*

Use the API's current methods and routes. Adding a log entry through the
documented API example does not automatically send it to the Timeline.
[Community Flow-editing scripts](Flow-Logging-Scripts) are separate tools:
back up and inspect a disposable Flow before allowing a script to change it.
