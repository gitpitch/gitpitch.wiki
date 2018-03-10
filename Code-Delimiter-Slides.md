The code slide-delimiter allows you to automatically load code from any file within your git repo directly into a [code-block](Code-Slides) on any slide within your presentation.

The code delimiter syntax is simple, it takes the following arguments:

1. A relative path to any source file within your repo and
1. A source code [lang](Code-Delimiter-Slides#code-highlighting-language-hint) hint
1. An optional `title` argument to inject a text title above the code block
1. An optional `color` argument to fill the non-code sections of the slide background 


```
---?code=path/to/source.file&lang=language-hint
```

Any slide on which this new code slide-delimiter has been set will automatically render a Markdown code-block. The contents of this code-block will be the contents of the file specified on the delimiter.

For example, assume the file src/main.go is found within your repo with the following content:

```
package main

import "fmt"

func main() {
    fmt.Println("Hello, world!")
}
```

Using the new code slide-delimiter, you can automatically convert the contents of this file into a code-block within a slide in your presentation with just one line of markdown in your PITCHME.md:

```
---?code=src/main.go&title=Gophers Rule!
```

This code-block is then rendered by GitPitch as follows:

[[images/gp-code-delimiter-slide-go.jpg]]

The code slide-delimiter makes it simple to load any file, regardless of programming language, into any slide in your GitPitch presentations.

This also means that you no longer need to copy-and-paste code into your PITCHME.md if it already exists within your repo. As an added bonus, when you change source files in your repo, the source code shown in your presentation is automatically updated too.

#### See [here](Displaying-Markdown-Within-Markdown) if you want to render raw markdown within a markdown slide.


### Code Highlighting Language-Hint

GitPitch depends on the [highlight.js](https://highlightjs.org/) library in order to apply _syntax-highlighting_ to code rendered within presentations. And this library does an excellent (but not always perfect) job taking any arbitrary block of code, identifying the language for that code block, and then rendering it appropriately.

However, rather than leaving language detection to the underlying library GitPitch provides a way to tell the underlying library how to render your code by providing a _language hint_.

The use of a _language hint_ ensures that the correct escaping is applied (if any) for your source code when being rendered into the presentation. This is especially important if you are attempting to present code that uses markup syntax, such as `HTML`, `XML`, `PHP`, etc.

To specify a _language hint_ for your source file use the `lang` option on any code-delimiter as follows:

```
---?code=path/to/source.file&lang=language-hint
```

For example, use the `lang` option to ensure a `header.py` file is rendered with appropriate syntax-highlighting:

```
---?code=src/header.py&lang=python
```

The `language-hint` is a [highlight.js library alias](http://highlightjs.readthedocs.io/en/latest/css-classes-reference.html?highlight=language%20class#language-names-and-aliases) that identifies a specific language.

**The following [sample presentation](https://gitpitch.com/gitpitch/code-presenting) is provided so you can see these features in action.**