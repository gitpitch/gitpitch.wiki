[[images/gp-banner.jpg]]

The [Code Slides](Code-Slides) page on this Wiki introduced us to the use of standard code blocks within our `PITCHME.md`. GitPitch renders these code blocks using code-aware syntax highlighting to ensure code snippets looks their best within your slideshows.

But sometimes even within a code block, as presenters we need to emphasize a specific section of the block to our audience. And with the GitPitch code highlighting feature we can do exactly that.  

#### 1. Code Highlights

GitPitch introduces a simple syntax that can used following any standard code block in your `PITCHME.md` to highlight one or more sections of the block. Each highlighted section is identified using the following syntax:

```
@[range]
```

Where `range` identifies a range of one or more line numbers within the block that will be highlighted on the slide. For example, to identify a ranger for the first three lines within a block use the following syntax:

```
```
@[1-3]
```

[[images/gp-code-frags-no-notes.png]]

[[images/gp-code-frags-no-notes.gif]]

#### 2. Code Highlights With Notes

[[images/gp-code-frags-with-notes.png]]

[[images/gp-code-frags-with-notes.gif]]
