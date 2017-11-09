[[images/gp-banner.jpg]]

GitPitch is a presentation tool powered by markdown. When you add markdown to your `PITCHME.md` file, that markdown is pre-processed and then rendered as a slideshow presentation.   

#### But what if you want to render raw markdown within a markdown slide?

The **only supported way to render raw markdown code** within a slide is to **use a [code delimiter](Code-Delimiter-Slides)** that points to a markdown file within your repo. This file must have a `.md` extension. For example, your code-dilimiter could point at `src/md_snippet.md`.

> Important! Do not use static code blocks to render raw markdown on your slides. Doing so will very likely result in serious rendering problems.

Any markdown code within your code-delimiter markdown file will be rendered simply, as plain text within a standard code-block on your slide. If your code-delimiter markdown file itself contains code-blocks, those blocks will be rendered with the following restrictions:

1. Your markdown code-block will not be rendered with syntax-highlighting.
2. If you use triple back-ticks notation to indicate a code-block, the ticks will be displayed as double back-ticks. You can use Markdown indentation notation to display a code block which helps to avoid this triple-tick issue.

If you do use triple back-ticks notation you can add a note to your slides if you think it is important enough to point out that triple back-ticks are required.

These restrictions exist to ensure your injected raw markdown does not break the rendering of your overall slideshow presentation.  
 