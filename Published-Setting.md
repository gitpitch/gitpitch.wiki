[[images/gp-banner.jpg]]

The `Published Setting` gives a presentation author the ability to flag a presentation as `published`. This setting can be used to tell GitPitch that the development phase of the presentation is over and the author is ready to present or share the presentation with their audience.

When activated the GitPitch menus are simplified. The `Git Service` and `Theme` panels which are typically only used during development are automatically hidden. The `Home` panel and the `Table-of-Contents` panel are still shown so the audience still has access to the features within these panels. 

To activate the `Published Setting` for your slideshow presentation, just add the following entry to your **PITCHME.yaml** file:

```
published : true
```

As soon as the **PITCHME.yaml** is pushed to your Git repo your slideshow will be rendered as a `published` presentation.

