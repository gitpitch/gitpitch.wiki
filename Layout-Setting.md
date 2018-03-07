The `Layout Setting` gives you the ability to set an alignment policy for your slide content.

GitPitch supports six distinct layouts. The supported layouts are named `center`, `center-left`, `center-right`, `top`, `top-left`, and `top-right` respectively.

By default, GitPitch slide content is rendered using the `center` layout.

Using the `Layout Setting` you can specify the use of a fixed alignment for your slideshow using the `layout` property in the corresponding **PITCHME.yaml**.

For example, to assign the `top-right` layout as the fixed `Layout Setting` for your slideshow presentation, just add the following entry to your **PITCHME.yaml** file:

```
layout : top-right
```

As soon as the **PITCHME.yaml** is pushed to your Git repo your slideshow will be rendered using the `top-right` alignment.
