[[images/gp-banner.jpg]]

By default, the GitPitch server will look for your `PITCHME.md` and optionally a `PITCHME.yaml` file in the root directory of your repository. Using the standard GitPitch URL these `PITCHME` files can be accessed by the server on any `branch` within your repo and turned into a slideshow presentation as follows:

```
https://gitpitch.com/user/repo/branch
```

### Working with Multiple Presentations

Sometimes you may find yourself wanting to build a series of presentations within a single branch within your Git repo. Collectively these presentations may share common assets such as images, backgrounds, and even custom CSS styling. The management of these assets can be a lot easier when there is only a single copy of each asset and that asset is maintained within a dedicated branch for your presentations.

GitPitch provides a simple mechanism that allows you to tell the server to look for the `PITCHME.md` and optionally a `PITCHME.yaml` file in a custom sub-directory within your repository. This gives you the ability to create multiple presentations within a single branch using a unique sub-directory for the individual content of each presentation.




