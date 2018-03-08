The `Logo Setting` gives you the ability to brand your slideshow presentations by placing a logo graphic in the top-left corner of every slide in the presentation.

For example, to assign `logo.png` as the `Logo Setting` for your slideshow presentation, just add the following entry to your **PITCHME.yaml** file:

```
logo : assets/logo.png
```

Both relative and absolute paths to the image file can be specified for this property.

As soon as the **PITCHME.yaml** is pushed to your Git repo your slideshow will display `logo.png` in the top-left corner of every slide.

This feature provides an opportunity to brand your slideshow presentation for a given audience:

- Add a custom logo for your project, library or framework
- Add a custom logo for your business
- Add a custom logo for the meetup or conference where you'll be presenting

### Logo Positioning

As noted above, by default your logo will be positioned in the top-left corner of every slide. However, you can change the position of your logo by specifying a `logo-position` property in your PITCHME.yaml.

The `logo-position` property can take the following values:

1. top-left (default)
2. top-right
3. bottom-left
4. bottom-right

For example, to position your logo in the `top-right` position for your slideshow presentation, just add the following entry to your **PITCHME.yaml** file:

```
logo-position : top-right
```

The `logo-position` property should be used in conjunction with the `logo` property. It has no effect if you have not specified a value for the `logo` property in your PITCHME.yaml.
