[[images/gp-banner.jpg]]

The principal recommendation for developers creating GitPitch slideshow presentations is to use a `feature branch` within your Git repo when developing presentation content. Doing so is beneficial for the following reasons:

1. Feature branches are generally recommended for developing any content under Git source control, code or presentation.
2. Feature branches benefit from special developer friendly [GitPitch Caching](GitPitch-Caching) behavior.



### Single Presentation per Repo Branch

By default, the GitPitch server will look for your `PITCHME.md` and optionally a `PITCHME.yaml` file in the root directory of your repository. Using the standard GitPitch URL these `PITCHME` files can be accessed on any `branch` within your repo and turned into a slideshow presentation as follows:

```
https://gitpitch.com/user/repo/branch
```

### Multiple Presentations per Repo Branch


