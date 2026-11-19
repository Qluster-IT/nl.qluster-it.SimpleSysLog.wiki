# Add Something to the Syslog

[Home](Home) · [Devices](Devices) · [Syslog client](Syslog-client) · [Flowcards](Syslog-client-Flowcards) · [Actions](Syslog-client-Flowcards-Actions)

Send a message to the receiver configured on the chosen Syslog client.

## Arguments and output

Select the **device**, enter **Message**, and optionally supply **App/group**, **Severity** and **Facility**. The group becomes the outgoing application name; otherwise the device's App name is used. Message and group accept tokens and [BLL coding](BLL-Coding). See [levels](Severities) and [categories](Categories). The action has no output tokens. Its send is asynchronous; a successful Flow action does not prove the receiver stored the message.

With the device's local-copy option on, an explicit action also writes a local entry; automatic forwarding of an already local entry does not add another copy.

## Example

1. Set up a [Syslog client](Syslog-client) and a reachable receiver on your trusted network.
2. Create a test Flow and add this device action. Select the client; set Message to `Door test`, App/group to `Entry`, Severity to **Notice**, Facility to **Device**.
3. Run the Flow. Check the receiver for the message; if local copying is enabled, check [App settings](App-Settings) too. If missing, follow [troubleshooting](Troubleshooting#a-syslog-client-cannot-send-a-message).

![The actual Syslog client and Syslog server choices in Homey](images/syslog-directions-browser.png)

*The actual Syslog client and Syslog server choices in Homey. Choose the role described on this page; no device was added.*
