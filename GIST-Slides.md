The GIST slide-delimiter allows you to automatically load code from any [GitHub GIST](https://gist.github.com/) into a [code-block](Code-Slides) on any slide within your presentation.

> Live GIST presentation demo available [here](https://gitpitch.com/gitpitch/gist-code-presenting).

The GIST delimiter syntax is simple, it takes the following arguments:

1. GIST identifier and
1. A source code [lang](Code-Delimiter-Slides#code-highlighting-language-hint) hint
1. An optional `file` argument identifying a specific file on the GIST
1. An optional `title` argument to inject a text title above the GIST code block
1. An optional `color` argument to fill the non-code sections of the slide background 

```
---?gist=onetapbeyond/494e0fecaf0d6a2aa2acadfb8eb9d6e8&lang=Scala
```

Any slide on which this GIST slide-delimiter has been set will automatically render a Markdown code-block. The contents of this code-block will be the contents of the GIST specified on the delimiter.

GitHub GIST are a fantastic way to share code, notes, and snippets. Now GIST can also be used as a great building block when building GitPitch presentations. 

GIST can be embedded within `horizontal` and `vertical` slides in a GitPitch presentation. The following example demonstrates a `vertical` GIST slide that displays a snippet of Scala code:

```
+++?gist=onetapbeyond/494e0fecaf0d6a2aa2acadfb8eb9d6e8&title=Sample Code
```

Using GIST slides, GitPitch developers enjoy all of the benefits of GitHub GIST, including 100% reusable code snippets combined with features unique to GitPitch including [code presenting](Code-Presenting) and beautiful code-syntax highlighting.