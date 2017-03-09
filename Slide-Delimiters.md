[[images/gp-banner.jpg]]

When creating the content for your slideshow presentation within a **PITCHME.md** markdown file you need to be able to distinguish between one slide and the next. This is achieved very simply using a GitPitch convention within Markdown that indicates the start of each new slide.

As both `horizontal` and `vertical` slides are supported by GitPitch each has it's own unique delimiter.

To denote the start of a horizontal slide simply add the following delimiter in your Markdown:

```
---
```

To denote the start of a vertical slide simply add the following delimiter in your Markdown:

```
+++
```

> Note: The old `#HSLIDE` and `#VSLIDE` delimiters have been retired. We recommend using these new, simplified slide delimiters in all future presentations.

By using a combination of `horizontal` and `vertical` slides you can customize the navigation within your slideshow presentation. Typically `vertical` slides are used to present information below a top-level `horizontal` slide.

For example, a very simple two slide **PITCHME.md** presentation can be created as follows:

```
---

Hello, World!

---

The End :)
```

As the delimiter for the opening slide in every presentation is implicit this two slide **PITCHME.md** presentation can be further simplified as follows:

```
Hello, World!

---

The End :)
```
 
A **PITCHME.md** presentation that uses both `horizontal` and `vertical` slides can be created as follows:

```
Hello!

+++

Hola!

---

Goodbye!

+++

Adiós!

```

> See [Custom Slide Delimiters](Custom-Slide-Delimiters) to learn how to configure custom delimiters for your presentations. Can be very useful to ensure compatibility with 3rd party Markdown editing tools.