The `Loop Setting` gives you the ability to configure your slideshow to permit navigation from the last slide directly back to the first slide.

By default, this type of looping navigation is disabled. To enable the `Loop Setting` for your slideshow, just add the following entry to your PITCHME.yaml file:

```
loop : true
```

As soon as the **PITCHME.yaml** is pushed to your Git repo your slideshow will permit looping navigation for your slideshow.

> Note: If the `Auto Slide Setting` is also enabled then your slideshow will automatically progress in a loop forever unless the user actively pauses the slideshow.