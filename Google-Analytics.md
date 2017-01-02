[[images/gp-banner.jpg]]

GitPitch supports Google Analytics tracking for your GitPitch presentations. To enabled this feature, simply add the `gatoken` property to the `PITCHME.yaml` for your presentation. For example:

```
gatoken : 1A2B3C4D5E6F7G8I
```

Where `1A2B3C4D5E6F7G8I` should be replaced with your actual GA token code.

Once this token is made available GitPitch will use it to register with GA when rendering your presentation. It may take up to 24 hours for GA to start displaying initial viewing statistics. 
