[[images/gp-banner.jpg]]

GitPitch supports Google Analytics tracking for your GitPitch presentations. To enabled this feature, do as follows:

1. Log into [Google Analytics](https://analytics.google.com)
2. Create a new GA Property
3. For your new GA Property, specify `https://gitpitch.com` as the property URL

When your new GA Property has been created look under `Tracking Info` to find your new GA `tracking code`.


The final step is to simply register this GA `tracking code` using the `gatoken` property to the `PITCHME.yaml` for your presentation. For example, add the following to your `PITCHME.yaml`:

```
gatoken : UA-1111111-1
```

In place of `UA-1111111-1` you should be using your newly generated GA `tracking code`.

Once this token is made available GitPitch will use it to register with GA when rendering your presentation. It may take up to 24 hours for GA to start displaying initial viewing statistics. 
