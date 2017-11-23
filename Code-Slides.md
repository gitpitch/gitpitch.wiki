[[images/gp-banner.jpg]]

This page introduces the use of Markdown static code blocks within GitPitch presentations. For more advanced code presentation features see GitPitch [Code Delimiter Slides](Code-Delimiter-Slides), [GIST Delimiter Slides](GIST-Slides), and the exciting [Code Presenting](Code-Presenting) feature.

The [GitHub Help](https://help.github.com/articles/creating-and-highlighting-code-blocks/) explains the basic creation of code blocks in markdown. Here is an example Markdown code block denoted by opening and closing triple backticks:

[[images/gp-code-sample.png]]

This Markdown code block is rendered within a GitPitch slideshow presentation as follows:

[[images/gp-code-rendered-sample.png]]

Code syntax highlighting is enabled by default for all Markdown code blocks within GitPitch presentations. GitPitch syntax highlighting is powered by [highlight.js](https://highlightjs.org/) which offers support for 162 languages and 74 distinct visual styles.

### Code Highlighting Language-Hint

GitPitch depends on the [highlight.js](https://highlightjs.org/) library in order to apply _syntax-highlighting_ to code rendered within presentations. And this library does an excellent (but not always perfect) job taking any arbitrary block of code, identifying the language for that code block, and then rendering it appropriately.

However, rather than leaving language detection to the underlying library GitPitch provides a way to tell the underlying library how to render your code by providing a _language hint_.

The use of a _language hint_ ensures that the correct escaping is applied (if any) for your source code when being rendered into the presentation. This is especially important if you are attempting to present code that uses markup syntax, such as `HTML`, `XML`, `PHP`, etc.

To specify a _language hint_ for your static code block simply append an appropriate `lang` option immediately following the opening code-block triple backticks.


The `language-hint` is a [highlight.js library alias](http://highlightjs.readthedocs.io/en/latest/css-classes-reference.html?highlight=language%20class#language-names-and-aliases) that identifies a specific language.

### Code Highlighting Style

The default highlighting style used by GitPitch for dark-themed presentations is `github-gist`, and for light-themed presentations it's `hybrid`. However, a GitPitch developer can override this default and customize the syntax highlighting style for any presentation. See the [Highlight Setting](Highlight-Setting) page for further details. 

#### See [here](Displaying-Markdown-Within-Markdown) if you want to render raw markdown within a markdown slide.

