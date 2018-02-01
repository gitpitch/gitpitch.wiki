[[images/gp-banner.jpg]]

As developers we are accustomed to writing our code in a modular fashion, making use of files and directories to partition our code in meaningful ways. GitPitch supports this same modular approach for presentation markdown.

By specifying an `?include=path/to/external.md` value when declaring a slide delimiter in your `PITCHME.md` markdown file you can now include markdown from external files. 

> Important! The **?include=** delimiter can only be used in the **top-level PITCHME.md**. Never within the external files being included.

For example, a complete `PITCHME.md` may look as follows:

```
## Modular Markdown Demo

---?include=md/intro.md

---?include=md/demo.md

---?include=md/summary.md
```

This simple example demonstrates the inclusion of three markdown files found in the `md` directory. The included markdown files can contain any number of slides using the standard [slide delimiters](Slide-Delimiters). See the following [sample presentation](https://gitpitch.com/gitpitch/feature-demo/modular-markdown) for a detailed demonstration of modular presentation design.

#### Composable Presentations

By partitioning your presentation markdown into a set of distinct `topic` files you also have the ability to create multiple, distinct presentations using the simple `include` mechanism described above.

For example, imagine you are building a `HTML5` presentation that introduces `HTML`, `CSS`, `JavaScript`. Your repository directory sturcture may look as follows:


```
- PITCHME.md
- course
    - html/PITCHME.md
    - css/PITCHME.md
    - js/PITCHME.md
    - topics
        - html.md
        - css.md
        - js.md
        - html-tags.md
        - css-selectors.md
        - box-model.md
        - display.md
        - etc, etc...
```

The main presentation covering all topics could be provided by the `PITCHME.md` found in the root directory of your repository.

However, using subsets of the same markdown content found under the `course/topics` directory you could create sub-presentations that focus on specific technology such as `course/html/PITCHME.md`, `course/css/PITCHME.md` and `course/js/PITCHME.md`.

See the [Asset Sharing](Asset-Sharing) wiki page for details on how you can expose these sub-presentations that live outside of the root directory of your repository.