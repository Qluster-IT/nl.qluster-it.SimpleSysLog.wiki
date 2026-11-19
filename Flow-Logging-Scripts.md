# Flow logging scripts

[Home](Home) · [Flows](Flows)

The [community topic](https://community.homey.app/t/app-pro-simple-sys-log-use-this-app-for-simple-sys-logging/77533/6) discusses optional scripts that edit Flow definitions. They are separate community tools, not automatic logging supplied by this app.

## Automatically add logging

Back up the Flows first. Read the script and its latest discussion, select a single disposable test Flow, and check its result before expanding the selection. Scripts and Homey's API can change; an old script is not a guarantee of compatibility. For a safer first step, [add a logging action manually](Getting-Started#add-your-first-log-entry).

![Simple (Sys) Log action card in a sample Flow](images/first-log-browser.png)

## Remove Flow cards

> **Warning:** a cleanup script can remove cards and connections from Flows. Check its target app ID and selection, keep any dry-run option enabled, and review the result before applying changes.

After testing, check the Flow and [log view](App-Settings).

![Simple (Sys) Log action card that a cleanup script can remove](images/first-log-browser.png)
