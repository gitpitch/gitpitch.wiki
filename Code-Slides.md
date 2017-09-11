[[images/gp-banner.jpg]]

There are three ways to embed code within a GitPitch slideshow presentation:

1. Use Markdown Code Blocks
1. Use GitPitch [Code Delimiter Slides](Code-Delimiter-Slides)
1. Use GitPitch [GIST Delimiter Slides](Gist-Slides)
1. Use GitPitch [Image Slides](Image-Slides)

This page introduces basic Markdown code blocks for GitPitch developers. For more advanced code presentation features see GitPitch [Code Delimiter Slides](Code-Delimiter-Slides) and the exciting [Code Presenting](Code-Presenting) feature.

The [GitHub Help](https://help.github.com/articles/creating-and-highlighting-code-blocks/) explains the basic creation of code blocks in markdown. Here is an example Markdown code block denoted by opening and closing triple backticks:

[[images/gp-code-sample.png]]

This Markdown code block is rendered within a GitPitch slideshow presentation as follows:

[[images/gp-code-rendered-sample.png]]

Code syntax highlighting is enabled by default for all Markdown code blocks within GitPitch presentations. GitPitch syntax highlighting is powered by [highlight.js](https://highlightjs.org/) which offers support for 162 languages and 74 distinct visual styles.

The default highlighting style used by GitPitch for dark-themed presentations is `github-gist`, and for light-themed presentations it's `hybrid`. However, a GitPitch developer can override this default and customize the syntax highlighting style for any presentation. See the [Highlight Setting](Highlight-Setting) page for further details. 


 

