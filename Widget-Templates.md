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

![Template import controls](images/twf-import-browser.png)

*Paste a TWF template here and choose **Read template** to review it.*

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

![Template export controls](images/twf-export-browser.png)

*Select a saved custom design or theme before exporting; built-in items must be copied first.*

## Browse the Widget Exchange

1. In **Settings → Widgets**, open **Templates**, then select **Templates**
   again to browse the catalog.
2. Search by title, description or author. Use the star beside a template to
   add or remove a favorite. Sort by **Newest**, **Oldest**, **Name**,
   **Likes**, or **Favorites**. The chosen order is saved; **Newest** is the
   default.
3. Use **Show previews** to compare collapsed entries. Select a template's
   title to expand its author, likes, description, posted images and actions.
   The expanded entry shows those details instead of its live preview; other
   previews remain visible. Your preview preference is saved.
4. Choose **Import** on an expanded entry. Review the design and theme, select
   the parts you want, and **Save** before choosing them on your widget. Use
   **View post** to see the original community post.

Use **Refresh** to reload community entries. The app reads and validates
templates from the
[Simple (Sys) Log exchange topic](https://community.homey.app/t/162351).
If there are no matching templates, clear the search and refresh. The catalog
may also be empty if no valid templates have been posted; you can still export
a TWF and import it directly. Follow the topic's posting guidance.

When a template includes images, select an image to open it larger. Use the
plus/minus buttons to zoom from 100% up to 500%; on touchscreens, pinch to zoom.
On a computer, hold **Ctrl** while scrolling to zoom, then drag the enlarged
image to pan. Select **Close image** to return to the catalog.

![Community template catalog controls](images/twf-catalog-browser.png)

*Search and sort the catalog, toggle previews, and select a template for details.*

Next: [apply the saved design or theme](Log-Viewer#widget-settings) or
[troubleshoot a failed import](Troubleshooting#a-template-will-not-import-or-copy).
