[[images/gp-banner.jpg]]

The `Published Setting` gives a presentation author the ability to flag a presentation as `published`. This tells GitPitch that the development phase of the presentation is over and the author is ready to present or share the presentation with their audience.

To activate the `Published Setting` for your slideshow presentation, just add the following entry to your **PITCHME.yaml** file:

```
published : true
```

Activation of the `published` setting is optional. However, as soon as the **PITCHME.yaml** is pushed to your Git repo your slideshow will be rendered as a `published` presentation.

When the `published` setting is activated two things happen:

**1.** The GitPitch menus for the corresponding presentation are hidden (closed) by default.

**2.** The GitPitch menus for the corresponding presentation are automatically simplified:

[[images/gp-menu-dev-pub.jpg]]

Viewed from left-to-right, the screenshots show the `development` menus and the simplified `published` menus respectively.

Within the `published` menus, the `Git Service` and `Theme Chooser` panels which are typically only used during development are hidden. The `Home` panel and the `Table-of-Contents` panel are still available so the author and the audience still has access to the features within these panels. 


