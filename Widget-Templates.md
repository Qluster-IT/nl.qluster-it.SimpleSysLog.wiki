# Widget templates (TWF)

[Home](Home) · [Widget designer](Widget-Designer) · [Log viewer widget](Log-Viewer)

TWF stands for **The Widget File**. It is shareable text for a design, a theme
or both. It does not contain your log entries, dashboard filter choices or
Android links. Use the entire text from a **SimpleSysLog / LogViewer** template.
The app accepts its v1 format, including text copied from a fenced code block;
templates for other apps or widget families are not interchangeable.

## Install a template

1. Copy a complete TWF, including its opening and closing markers. For a first
   test, create one yourself using the steps below.
2. In [Settings → Widgets](Widget-Designer), open **Templates → Import**,
   paste the TWF, then choose **Read template**.
3. Review the design/theme and preview. Choose which parts to install when
   both are present. Give the imported items distinct names and **Save**.
4. In the dashboard widget's settings, select the newly saved item under
   **Design**, **Theme**, or both. Check that the log still shows your entries.

![Illustration of copying an entire LogViewer TWF, reviewing it and applying the saved item](images/twf-import.svg)

*Illustration: importing adds choices to the designer; it does not switch an existing dashboard widget for you.*

## Create or share a template

1. Save any design or theme edits. Go to **Templates → Export** and select
   the design, theme, or both.
2. Choose **Create TWF** and wait for preview generation. The preview images
   are light first, then dark, with example entries for all eight severity
   levels. They do not use your real log.
3. Use **Copy TWF** to share only the template text. To share the illustrated
   forum post, use the automatic rich clipboard copy when it succeeds, or
   **Copy post and images** to retry. On insecure HTTP, automatic copy is
   skipped; follow the manual-copy instructions or reopen settings over HTTPS.
4. To post when the exchange topic is accepting submissions, use the
   forum's rich-text editor, paste once, add a description if you like, and
   wait for both images to upload. Copying just the TWF replaces the copied
   forum post; copy the post again before using the forum shortcut.

![Illustration showing two outputs from Create TWF: template text and a post with two previews](images/twf-export.svg)

*Illustration: copy the TWF for installation elsewhere, or copy the whole post to include the light and dark previews.*

## Browse the Widget Exchange

Open **Templates** inside the Templates screen. Search or sort the list, use
favorites to keep track of a design you like, and toggle previews if you
want a visual comparison. Use **Refresh** to reload community entries and
open a template's source post for context. The app reads and validates
templates from the [Simple (Sys) Log exchange topic](https://community.homey.app/t/162351).
An empty catalog can mean no valid templates have been posted; you can still
export a TWF and import it directly. Follow the topic's posting guidance.

![Illustration of the Widget Exchange controls for finding and previewing community templates](images/twf-catalog.svg)

*Illustration: search or sort the list, turn on previews to compare results, and refresh to check for new entries.*

Next: [apply the saved design or theme](Log-Viewer#widget-settings) or
[troubleshoot a failed import](Troubleshooting#a-template-will-not-import-or-copy).
