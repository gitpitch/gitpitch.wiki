[[images/gp-extras.jpg]]

Click the `Print Version (.pdf)` link in the slideshow presentation menu to have the presentation turned into a `PDF` document which you can then save-and-download or print directly from your browser.

There are two printing options as shown in the print menu:

[[images/gp-printing.png]]

#### Generate PDF on Server

The `Generate PDF on Server` option causes your presentation to be converted into a `PDF` document that is then loaded in a new browser window. 

>> Depending on the size and complexity of your slideshow presentation generating a PDF can take anywhere from a few seconds seconds to a couple of minutes, so it may require a little patience. Also see the note in the [GitPitch Caching](GitPitch-Caching#pdf) page regarding PDF caching associated with server-side generation.

#### Generate PDF in Browser

The `Generate PDF in Browser` option is only available if you are viewing your presentation in Chrome browser. When you select this print option a new browser window will open. Don't worry if the presentation rendering in the new window looks odd, the applied styling is only to support PDF generation. 

In the newly opened browser window do the following:

1. Open the in-browser print dialog (CTRL/CMD+P).
1. Change the **Destination** setting to **Save as PDF**.
1. Change the **Layout** to **Landscape**.
1. Change the **Margins** to **None**.
1. Enable the **Background graphics** option.
1. Click **Save**.

#### Why Two Print Options?

Sometimes the fonts used to render a presentation in the browser are not available to the print engine on the GitPitch server. As such, presentations rendered to PDF on the server do not always look the exact same as they appear in the browser. If you are unhappy with the rendering on the server I recommend trying rendering directly to PDF in the browser as described above.
