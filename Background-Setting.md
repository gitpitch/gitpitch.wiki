> **Please be a good GitPitch citizen and [size-optimize](https://tinypng.com) your presentation images**.

GitPitch supports the following `background` settings that are automatically applied to all slides when activated in a presentation's `PITCHME.yaml`:

1. [background](#1-background-setting)
1. [background-size](#2-background-size-setting)
1. [background-position](#2-background-position-setting)
1. [background-color](#3-background-color-setting)

## 1. Background Setting

The `background` setting gives you the ability to specify a default background image to be used by *all* slides within a presentation.

For example, to assign `bg.jpg` as the default background image for your slideshow presentation, just add the following entry to your **PITCHME.yaml** file:

```
background : assets/bg.jpg
```

Both relative and absolute paths to the image file can be specified for this property.

As soon as the **PITCHME.yaml** is pushed to your Git repo your slideshow will be rendered using `bg.jpg` as the background image on each slide.

This feature provides an opportunity to create highly-customized, visually unique slideshow presentations. For best results, use high-resolution background images.

> Note: The `Background Setting` can be overridden on individual slides using [Slide Background Images](Image-Slides#background).

## 2. Background-Size Setting

By default, background images are stretched to fill 100% width and 100% height of the slideshow window. Using a `background-size` setting you can change how background images are scaled or stretched to fill slide backgrounds. For example:

```
background-size : auto 90%
```

The `background-size` property maps to the corresponding CSS property of the same name. This property can be used to specify the size of a slide's background image. A background image can be left to its natural size, stretched to a new size, or constrained to fit the available space while preserving its intrinsic proportions.

For details and numerous examples, see the following [background-size CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) article on Mozilla.

## 3. Background-Position Setting

By default, background images within GitPitch slides are centered. Using a `background-position` setting you can change the positioning of your background images relative to the edges of your slides. For example, each of the following samples demonstrate valid values for this setting:

```
background-position : right 

background-position : 25% 75%; 

background-position : bottom 10px right 20px; 
```

Note, multiple sample values for this setting are shown above. Only a single value should ever be used for this setting within your own `PITCHME.yaml`.

Typically this property is used in conjunction with the `background-size` and `background-color` properties.

The `background-position` property maps to the corresponding CSS property of the same name. For details and numerous examples, see the following [background-position CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/background-position) article on Mozilla.

## 4. Background-Color Setting

By default, the background color for any slide is determined by the active [presentation theme](https://github.com/gitpitch/gitpitch/wiki/Theme-Setting). Using the `background-color` setting you can change the background color to a custom value. This can be very useful when you are using the `background-size` setting and background images do not fill the entire slide. The exposed background area on the slide can be filled with a suitable color. For example:

```
background-size : auto 80%
background-color : #74992e;
```

The `background-color` property maps to the corresponding CSS property of the same name. For details and numerous examples, see the following [background-size CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) article on Mozilla.
