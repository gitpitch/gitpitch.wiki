[[images/gp-banner.jpg]]

The code slide-delimiter allows you to automatically load code from any file within your git repo directly into a [code-block](Code-Slides) on any slide within your presentation.

The new code delimiter syntax is simple, it just takes a relative path to any source file within your repo:

```
---?code=path/to/source.file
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
---?code=src/main.go
```

This code-block is then rendered by GitPitch as follows:

[[images/gp-code-delimiter-slide-go.jpg]]

The code slide-delimiter makes it simple to load any file, regardless of programming language, into any slide in your GitPitch presentations.

This also means that you no longer need to copy-and-paste code into your PITCHME.md if it already exists within your repo. As an added bonus, when you change source files in your repo, the source code shown in your presentation is automatically updated too.