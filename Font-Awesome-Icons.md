GitPitch provides a simple syntax that can be used to render [Font Awesome Icons](http://fontawesome.io/icons/) within a slide. See the following [feature presentation](https://gitpitch.com/gitpitch/feature-demo/fontawesome-shortcut-syntax) for a live demonstration.

### Basic Syntax

The syntax is as follows:

```
@fa[icon-name]
```

Where `icon-name` identifies any of the over 600 Font Awesome icons listed in the following [icon gallery](http://fontawesome.io/icons/).

For example, to render the `fa-code-fork` icon within a slide use the following syntax:

```
@fa[code-fork]
```

### Basic Syntax with Label

You can also associate a text label alongside any icon using the following syntax:

```
@fa[thumbs-up](Sounds good to me!)
```

### Resizing Icons

Just as you can control the size of Font Awesome icons when used directly within HTML pages you can easily control the size of any icon within your GitPitch slides.

```
@fa[umbrella fa-size]
```

Here `fa-size` can take any of the following values for progressively larger icons: `fa-lg`, `fa-2x`, `fa-3x`, `fa-4x`, or `fa-5x`.

### Further Customizations

Beyond the use of icon labels and resizing controls you can create your own custom CSS styling rules and associate them with any icon. You can control the color of any icon, or create custom sizing for your icons. 

For example, activate [Custom CSS](Slideshow-Custom-CSS) for your presentations using the following CSS snippet:

```
.pink { color : #eba3ff; }
```

Now to apply this color to a Font Awesome icon on your slide simply use the new CSS class as follows:

```
@fa[puzzle-piece fa-spin pink]
```

The resultant icon will be rendered using the color identified by the `.pink` class. The icon when rendered will also automatically rotate thanks to the use of the `fa-spin` class, an animation class provided by Font Awesome library.

See the [Font Awesome Icons](https://gitpitch.com/gitpitch/feature-demo/fontawesome-shortcut-syntax) feature demo presentation for details.
