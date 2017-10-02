[[images/gp-banner.jpg]]

GitPitch automatically generates a table-of-contents for every presentation. And as you update your presentation content, GitPitch will automatically update the TOC for you.

The following screenshot demonstrates a table-of-contents for a sample presentation:

![TOC](images/gp-table-of-contents.png)

This new feature introduces a whole new way to browse, locate, and navigate presentation content. 

### Customizing Table-of-Contents

The label generated for each entry in your table-of-contents is automatically derived by GitPitch based on the content found on the corresponding slide. Sometimes that auto-generated label may not be exactly what you want.

So GitPitch allows you as the presentation author to override the label with custom labels on any slide. To add a custom label for your table-of-contents on any slide simply add the following syntax within your `PITCHME.md`:

```
@title[Some custom label]
```

You can add custom labels for any number of slides in your presentation. If no custom label is found, GitPitch will attempt to auto-generate a suitable label. If no such suitable label can be generated, the entry in the table-of-contents will simply identify the slide number. 

