[[images/gp-banner.jpg]]

GitPitch supports a speaker notes window that can be opened for all GitPitch online and [offline](Slideshow-Offline) presentations. The speaker notes window shows the current slide, and provides a preview of the upcoming slide. This window is therefore useful to presenters even if you haven't written any notes for your presentation.

The speaker notes windows also includes a timer that helps keep track of time once you launch the presentation. You can reset the timer at any point by simply clicking/tapping on it.

![Speaker Notes Window Screenshot](images/speaker-notes-screenshot.png)

The speakers notes window is powered by the `reveal.js` speaker notes plugin. To add a note to any slide simply add a `Note:` followed by the actual text of your note at the end of the slide. For example here is a simple slide with a note appended at the end:

```
## GitPitch Markdown Presentations for Everyone

Note:
Remember to explain why it's for everyone: no sign-up, nothing to install.
Just MD. Then git-commit.
```

Your notes are only displayed in the speaker notes window. By default, notes are not displayed when your presentation is viewed publicly at `gitpitch.com`.

To view a real-world GitPitch presentation that uses the speaker notes feature copy and open the following link in your browser:

```
https://gitpitch.com/onetapbeyond/gen_metrics
```

Simply open this sample presentation and then press the `s` key to open the speaker notes window directly in your browser.

## Speaker Notes PRO Tip #1!

If you are developing a presentation and are adding speaker notes to your slides you can quickly review the content of your notes by appending a `?n=true` to the GitPitch URL for your presentation. For example:

```
https://gitpitch.com/onetapbeyond/gen_metrics?n=true
```

When enabled as shown, your notes will appear at the bottom of your slides for quick review.