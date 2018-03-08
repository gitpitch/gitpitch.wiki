The `Layout Setting` gives you the ability to set an alignment policy for your slide content.

GitPitch supports six distinct layouts. The supported layouts are named `center`, `center-left`, `center-right`, `top`, `top-left`, and `top-right` respectively.

![Layouts](images/layouts.gif)

By default, GitPitch slide content is rendered using the `center` layout.

Using the `layout` property in your **PITCHME.yaml** you can specify the preferred alignment for your slide content.

For example, to assign the `top-right` layout as the fixed `Layout Setting` for your slideshow presentation, just add the following entry to your **PITCHME.yaml** file:

```
layout : top-right
```

As soon as the **PITCHME.yaml** is pushed to your Git repo your slideshow will be rendered using `top-right` alignment.