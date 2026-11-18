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

![Illustration of the optional HomeyScript connection to the app log](images/homeyscript-log.svg)

*Illustration: HomeyScript writes through the app API; the example does not need a separate Flow logging card.*

Use the API's current methods and routes. Adding a log entry through the
documented API example does not automatically send it to the Timeline.
[Community Flow-editing scripts](Flow-Logging-Scripts) are separate tools:
back up and inspect a disposable Flow before allowing a script to change it.
