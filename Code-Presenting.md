[[images/gp-banner.jpg]]

The [Code Block Slides](Code-Slides) and [Code Delimiter Slides](Code-Delimiter-Slides) Wiki pages introduce the use of standard code-blocks and a special code slide-delimiter for use within our `PITCHME.md`. GitPitch renders these code-blocks and source files using code-aware syntax highlighting to ensure each block looks its best within a presentation.

But sometimes we want to focus-on, emphasize and discuss specific sections of code within the block or source file. And with the introduction of the GitPitch _code-presenting_ we can do exactly that.  

#### 1. Code Presenting Markdown Syntax

GitPitch makes use of a simple code-fragment (CF) marker syntax to activate code-presenting within presentations.

The _CF-marker_ syntax always follows a standard code-block or code slide-delimiter in a `PITCHME.md`. Each _CF-marker_ cause one or more lines of code to be treated as a distinct code fragment, highlighted when in focus.

Each highlighted fragment is identified using the following syntax:

```
@[fragment-range]
```

Where `fragment-range` identifies a range of one or more line numbers within the code-block that we want highlighted on the slide. For example, to identify a range for highlighting just the first line appearing in a code-block use the following syntax:

```
@[1]
```

To identify a multi-line `fragment-range` covering the second, third, and fourth lines in a code-block use the following syntax:

```
@[2-4]
```

The following example shows a more complete sample code-block from a `PITCHME.md` file. Within the Markdown, the code-block is followed by a number of _CF-markers_:
 
[[images/gp-code-frags-no-notes.png]]

Thanks to some GitPitch pre-processing the _CF-markers_ are automatically converted into [slide-fragments](Fragment-Slides) that allow us to step-through the code-block highlighting one fragment at a time. The following animated-gif shows how the code-block for this example is then rendered within a GitPitch slideshow presentation:

[[images/gp-code-frags-no-notes.gif]]

Each highlighted code-block behaves like a [slide fragment](Fragment-Slides). As you navigate through your presentation each highlighted code-block is revealed in the order specified by the _CF-markers_ in your Markdown.

#### 2. Code Fragment Highlights With Notes

A further extension to the code-fragment highlighting feature is the use of optional notes that can be associated with individual _CF-markers_. If a note is associated with a code-fragment highlighting marker then that note is renderer on the slide directly below the code-block when the highlighted code-fragment is in focus. This can be very useful as these notes can help draw attention to key points regarding highlighted sections of code. 

The following example shows sample code-block from a `PITCHME.md` file. 

```
package main

import "fmt"

func main() {
    fmt.Println("Hello, world!")
}
```

Within the Markdown, the code-block is followed by a number of _CF-markers_ with notes:

```
@[1]
@[3]
@[5-7]
```

The following animated-gif shows how the code-block for this example is then rendered within a GitPitch slideshow presentation:

xxx

Again, each highlighted code-block behaves like a slide fragment. As you navigate through your presentation each highlighted code-block is revealed in the order specified by the _CF-markers_ in your Markdown.
See how the optional notes provided on the _CF-markers_ in this example are automatically rendered as text below the code-block on the slide. 
