[[images/gp-banner.jpg]]

The `Footnote Setting` gives you the ability to provide a custom message that will be displayed in the bottom-left corner of every slide in your presentation. Your custom message will override the default `Git Repository` message that is currently stamped on every slide.  

You can use the `footnote` property in your PITCHME.yaml file as follows:

```
footnote : "© 2016 One Tap Beyond Inc."
```

This setting also supports the use of arbitrary HTML fragments within footnotes. For example, if you want to replace the standard _text-based_ footnote with a link to a _table-of-contents_ within your presentation you can do so as follows. Within your `PITCHME.yaml`:

```
footnote : "<a href='#/2'>Presentation Menu</a>"
```

This will create a link in the footer location of your presentation that when clicked will automatically take the user to the second slide in the presentation.

If you inject custom HTML in this way then you are responsible for styling it. By default, HTML anchors are rendered using a _blue_ font color. Typically this default _blue_ does not look great alongside the GitPitch presentation themes. So it is recommended that you add a little style of your own.

For example, assuming you are using one of the dark themes then making your footnote-link _white_ helps it stand out:

```
footnote : "<a style='text-decoration:none; color: white;' href='#/2'>Presentation Menu</a>"
```

Note, in this example _text-decoration_ style on the link has also been disabled. This is recommended, but optional.

As an alternative to adding styling directly within your footnote HTML you could simply define a class on your HTML footnote anchor and then use [GitPitch custom css](Slideshow-Custom-CSS) to apply whatever styling changes you want for this link. Which approach you take is entirely up to you.

These `footnote` messages are visible on-screen when your slideshow presentation is being viewed both in `normal` and in `fullscreen` modes.
