[[images/gp-banner.jpg]]

The following Wiki pages introduce the main techniques for rendering source code within GitPitch presentations:

1. [Code Block Slides](Code-Slides)
1. [Code Delimiter Slides](Code-Delimiter-Slides)
1. [GIST Delimiter Slides](GIST-Slides)

GitPitch renders these static code-blocks, repo source files, and GIST file content using code-aware syntax highlighting to ensure each block looks its best within a presentation.

But sometimes we want to focus-on, emphasize and discuss specific sections of code within the block or source file. And with the introduction of the **GitPitch code-presenting** we can do exactly that.  

#### Code Presenting Preview

To give a quick idea what GitPitch code-presenting is all about, take a look at the following screen-capture of code-presenting in-action on a single slide within a GitPitch presentation:

[[images/gp-code-presenting-series.gif]]

Activated using standard slideshow navigations, code-presenting reveals a sequence of code-fragments. When revealed, a code-fragment is given sharp-focus while the surrounding code is automatically blurred. This means you and your audience can now enjoy distraction-free code-presenting within GitPitch.

To experience GitPitch code-presenting live see the following [presentation](https://gitpitch.com/gitpitch/code-presenting).

#### Code Presenting Markdown Syntax

GitPitch makes use of a simple code-fragment (CF) marker syntax to activate code-presenting within presentations.

The _CF-marker_ syntax always follows a standard code-block or code slide-delimiter in a `PITCHME.md`. Each _CF-marker_ causes one or more lines of code to be treated as a distinct code fragment, highlighted when in focus.

Each highlighted fragment is identified using the following syntax:

```
@[fragment-range]
```

> Note: ensure there is no space before the opening `@` in your CF markers. 

Where `fragment-range` identifies a range of one or more line numbers within the code-block that we want highlighted on the slide. For example, to identify a range for highlighting just the first line appearing in a code-block use the following syntax:

```
@[1]
```

To identify a multi-line `fragment-range` covering the second, third, and fourth lines in a code-block use the following syntax:

```
@[2-4]
```

To identify two or more non-contiguous slices of code within a single `fragment-range`, use the following syntax:

```
@[3, 5-7, 9]
```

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

Thanks to some GitPitch pre-processing the _CF-markers_ are automatically converted into [slide-fragments](Fragment-Slides) that allow us to step-through the code-block highlighting one fragment at a time. The following animated-gif shows how the code-block for this example is then rendered within a GitPitch slideshow presentation:

[[images/gp-code-presenting-go.gif]]

Each highlighted code-block behaves like a [slide fragment](Fragment-Slides). As you navigate through your presentation each highlighted code-block is revealed in the order specified by the _CF-markers_ in your Markdown.

#### Code Presenting With Annotations

The _CF-marker_ syntax also supports code-presenting with annotations. You can think of this feature as speaker-notes-for-code. Annotations are optional. An annotation can be associated with any _CF-marker_. For example:

```
@[1](Go package main for executable command)
```

If an annotation is associated with a _CF-marker_ then that annotation is automatically rendered on the slide, directly below the code-block when the highlighted code-fragment is in focus. Annotations can be used to draw attention to key points relating to the highlighted code.
