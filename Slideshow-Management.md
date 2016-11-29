[[images/gp-banner.jpg]]

By default, the GitPitch server will look for your `PITCHME.md` and optionally a `PITCHME.yaml` file in the root directory of your repository. Using the standard GitPitch URL these `PITCHME` files can be accessed by the server on any `branch` within your repo and turned into a slideshow presentation as follows:

```
https://gitpitch.com/user/repo/branch
```

### Working with Multiple Presentations

Sometimes you may find yourself wanting to build a series of presentations within a single branch within your Git repo. Collectively these presentations may share common assets such as images, backgrounds, and even custom CSS styling. And management of these assets may be a lot easier when a single copy of each asset is maintained in a single branch and simply made available to multiple presentations.

GitPitch provides a simple mechanism for you to tell the server to look for your `PITCHME.md` and optionally a `PITCHME.yaml` file in a custom sub-directory within your repository. Thisgives you the ability to create multiple presentations within a single branch using a unique sub-directory for each individual presentation.



