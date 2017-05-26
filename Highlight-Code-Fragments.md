[[images/gp-banner.jpg]]

The [Code Slides](Code-Slides) Wiki page introduced us to the use of standard code blocks within our `PITCHME.md`. GitPitch renders these code blocks using code-aware syntax highlighting to ensure each block looks its best within our presentations.

But sometimes even within a code block, we need to emphasize and discuss a specific section of the code block with our audience. With the introduction of the GitPitch code-fragment highlighting feature we can do exactly that.  

#### 1. Code Fragment Highlights

GitPitch introduces a simple syntax that can be used following any standard code block in a `PITCHME.md` to highlight one or more sections of the block. Each highlighted section is identified using the following syntax:

```
@[range]
```

Where `range` identifies a range of one or more line numbers within the block that will be highlighted on the slide. For example, to identify a range for just the first line appearing in a code block use the following syntax:

```
@[1]
```

To identify a single range covering the second, third, and fourth lines in a code block use the following syntax:

```
@[2-4]
```

The following example shows a more complete sample code block from a `PITCHME.md` file. Within the Markdown, the code block is followed by a number of code-fragment highlighting markers:
 
[[images/gp-code-frags-no-notes.png]]

Thanks to some GitPitch pre-processing the seven code-fragment highlighting markers shown here result in seven corresponding slide fragments that allow us to step-through the code block highlighting one section at a time. The following animated gif shows how the code block for this example is then rendered within a GitPitch slideshow presentation:

[[images/gp-code-frags-no-notes.gif]]

Each highlighted code block behaves like a [slide fragment](Fragment-Slides). As you navigate through your presentation each highlighted code block is revealed in the order specified by the code-fragment highlighting markers in your Markdown.

#### 2. Code Fragment Highlights With Notes

A further extension to the code-fragment highlighting feature is the use of optional notes that can be associated with individual code-fragment highlighting markers. If a note is associated with a code-fragment highlighting marker then that note is renderer on the slide directly below the code block when the highlighted code is in focus. This can be very useful as these notes can help draw attention to key points regarding highlighted code sections. 

The following example shows sample code block from a `PITCHME.md` file. Within the Markdown, the code block is followed by a number of code-fragment highlighting markers with notes:

[[images/gp-code-frags-with-notes.png]]

The following animated gif shows how the code block for this example is then rendered within a GitPitch slideshow presentation:

[[images/gp-code-frags-with-notes.gif]]

Again, each highlighted code block behaves like a slide fragment. As you navigate through your presentation each highlighted code block is revealed in the order specified by the code-fragment highlighting markers in your Markdown.
See how the optional notes provided on the code-fragment highlighting markers in this example are automatically rendered as text below the code block on our slide. 
