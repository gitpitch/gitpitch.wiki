[[images/gp-banner.jpg]]

There are three ways to embed images within a GitPitch presentation:

1. [Slide Inline Images](#inline)
1. [Slide Background Images](#background)
1. [Slideshow Background Images](Background-Setting)
1. [Image Animations / Workflows](Image-Animations-Workflows)

<a name="inline" />
#### Slide Inline Images

Using standard Markdown image syntax an image can be embedded within any slide. For a quick reference on image syntax see the [Mastering Markdown Guide](https://guides.github.com/features/mastering-markdown/). Here is an example that demonstrates how to embed an inline image found at a relative URL within a Git repo: 

```
![Logo](assets/logo.jpg)
```

> Note: **SVG** images are not supported at relative URLS. For **SVG** you must use absolute URLs external to your Git repo.

Alternatively, to embed an inline image found at an absolute URL external to the Git repo:

```
![Logo](http://spark.apache.org/images/spark-logo-trademark.png)
```

An image embedded in this way will appear inline, optionally surrounded by additional markdown content on the slide. For best results, use high-resolution images, ideally size optimized for use on the Web.

<a name="background" />
#### Slide Background Images

Slide background images are another feature powered by standard Markdown but unique to GitPitch. Background images scale to fill the entire background of any slide on which they are defined. This can provide an optimal viewing experience.

To embed a background image within a GitPitch slide simply specify an `image` value when declaring a [slide delimiter](Slide-Delimiters) in your PITCHME.md markdown file. For example, here is a declaration of a background image that can be found at a relative URL within a Git repo: 

```
#HSLIDE?image=assets/bg.jpg
```

> Note: **SVG** images are not supported at relative URLS. For **SVG** you must use absolute URLs external to your Git repo.

Here is a declaration of a slide background image that can be found at an absolute URL external to the Git repo: 

```
#HSLIDE?image=http://spark.apache.org/docs/latest/img/cluster-overview.png
```

Slide background images can be used in two distinct ways:

1. To display high resolution, diagrams, graphics or charts within a presentation.
1. As a styling tool that help to create a unique look and feel for an individual slide.

When used as a styling tool, GitPitch developers can add additional Markdown content to the slide which will be overlayed on top of the background image. For best results, use high-resolution background images, ideally size optimized for use on the Web.


