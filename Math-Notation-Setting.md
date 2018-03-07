The `Math Notation Setting` gives you the ability to enable and customize the [MathJax Configuration](http://docs.mathjax.org/en/latest/configuration.html#configuring-mathjax) for your slideshow presentations.

MathJax comes with a number of pre-defined and pre-compiled configurations that are supported by GitPitch. The list of configurations can be found [here](http://docs.mathjax.org/en/latest/config-files.html).

Select a configuration appropriate to your needs and then use the `Math Notation Setting` in your **PITCHME.yaml** file as follows:

```
mathjax : TeX-MML-AM_HTMLorMML-full
```

As soon as the **PITCHME.yaml** is pushed to your Git repo your slideshow will render math notation using the configuration indicated.