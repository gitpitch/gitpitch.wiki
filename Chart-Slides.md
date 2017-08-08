[[images/gp-banner.jpg]]

Add beautifully rendered line, bar, pie, radial, etc. charts to your presentation using the [reveal.js plugin for Chart.js](https://github.com/rajgoel/reveal.js-plugins/tree/master/chart).

[[[images/gp-charts.png]]](https://gitpitch.com/gitpitch/feature-demo/charts)

Open the following [sample presentation](https://gitpitch.com/gitpitch/feature-demo/charts) to see a live rendering of charts within a GitPitch presentation.

To activate charts in your own presentation simply add the following property to your `PITCHME.yaml` file:

```
charts : true
```

Once this property has been enabled in your `PITCHME.md`, a chart can be included in any slide by adding a canvas element with the `data-chart` attribute set to the desired chart type. The chart can be configured within the canvas body by a JSON string embedded into an HTML comment.

Check out the raw `PITCHME.md` [for the sample presentation](https://github.com/gitpitch/feature-demo/blob/charts/PITCHME.md) to see an example of how you can now add Chart.js charts to your presentation.

> Note, if your chart is driven by an external `csv` data file you must specify an absolute URL to that file. If your `csv` data file lives in your GitHub repo then you will need to use the absolute URL to the raw file. Relative paths *are not supported*.
