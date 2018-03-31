> **Please be a good GitPitch citizen and [size-optimize](https://tinypng.com) your presentation images**.

There are numerous ways to embed images within a GitPitch presentation:

1. [Slide Inline Images](#inline)
1. [Slide Background Images](#background)
1. [Slide Image Sizing + Scaling](#scaling)
1. [Slide Image Positioning](#positioning)
1. [Slide Image Background Color](#color)
1. [Slideshow Background Images](Background-Setting)
1. [Image Animations / Workflows](Image-Animations-Workflows)

<a name="inline" />

## 1. Slide Inline Images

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

## 2. Slide Background Images

Slide background images are another feature powered by standard Markdown but unique to GitPitch. Background images scale to fill the entire background of any slide on which they are defined. This can provide an optimal viewing experience.

To embed a background image within a GitPitch slide simply specify an `image` value when declaring a [slide delimiter](Slide-Delimiters) in your PITCHME.md markdown file. For example, here is a declaration of a background image that can be found at a relative URL within a Git repo: 

```
---?image=assets/bg.jpg
```

> Note: **SVG** images are not supported at relative URLS. For **SVG** you must use absolute URLs external to your Git repo.

Here is a declaration of a slide background image that can be found at an absolute URL external to the Git repo: 

```
---?image=http://spark.apache.org/docs/latest/img/cluster-overview.png
```

Slide background images can be used in two distinct ways:

1. To display high resolution, diagrams, graphics or charts within a presentation.
1. As a styling tool that help to create a unique look and feel for an individual slide.

When used as a styling tool, GitPitch developers can add additional Markdown content to the slide which will be overlayed on top of the background image. For best results, use high-resolution background images, ideally size optimized for use on the Web.

<a name="scaling" />

## 3. Slide Image Sizing + Scaling

GitPitch lets you take control of image sizing and scaling on a **per-slide** basis. This can be very useful when you are using image assets that do not share a common aspect-ratio with each other, or do not share a common aspect-ratio with the presentation itself.

To support custom sizing and scaling a new `size` option can be specified on the background-image delimiter as follows:

```
---?image=path/to/image.file&size=custom-size-config
```

Where `custom-size-config` can take any value that is valid on the [background-size css property](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size). These values include `auto`, `contain`, `cover`, `w% h%`, `auto h%`, etc. 

For example, the following snippet shows how you can ensure a `tall` image fits comfortably within your slide (with a 5% margin top and bottom) while maintaining its aspect-ratio which ensures it is clearly legible when rendered:

```
---?image=path/to/image.file&size=auto 90%
```

The default value for all background images if left unspecified is `100% 100%`. 

**The following [sample presentation](https://gitpitch.com/gitpitch/feature-demo/customize-image-size) is provided so you can see this feature in action.**

<a name="positioning" />

## 4. Slide Image Positioning

GitPitch lets you customize the position of background images on a **per-slide** basis. This can be very useful when you want to control image positioning, for example, in order to work alongside text within a slide.

To support custom positioning a `position` option can be specified on the slide image delimiter as follows:

```
---?image=path/to/image.file&position=custom-image-position
```

Where `custom-image-position` can take any value that is valid on the [background-position css property](https://developer.mozilla.org/en-US/docs/Web/CSS/background-position). These values include `center`, `left`, `right`, `25% 75%`, ` bottom 50px right 100px`, etc. 

For example, the following snippet shows how you can position a background image on the left side of a slide that uses `60%` of the slide width while filling the full height of the slide:

```
---?image=path/to/image.file&position=left&size=60% 100%
```

The default value for this position option is `center`.

Typically the `position` option is used in conjunction with the `size` and `color` options, which when combined give you complete control over the look of any slide.

<a name="color" />

## 5. Slide Image Background Color

By default, the background color for any slide is determined by the active [presentation theme](https://github.com/gitpitch/gitpitch/wiki/Theme-Setting). Using the `color` option you can change the background color to a custom value for an individual slide. This can be very useful when you are using the `size` option on an image delimiter where your image does not fill the entire slide. The exposed background area on the slide can be filled with a custom color of your choosing. 

To support custom background colors for individual slides a new `color` option can be specified on the `image` delimiter as follows:

```
---?image=path/to/image.file&size=auto 80&color=custom-color-config
```

Where `custom-color-config` can take any value that is valid on the [background-color css property](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color).

For example, the following snippet shows how any area on the slide not covered by the image will automatically be filled with a `black` background:

```
---?image=path/to/image.file&size=auto 80%&color=black
```

