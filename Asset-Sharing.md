[[images/gp-banner.jpg]]

By default, the GitPitch server will look for your `PITCHME.md` and optionally a `PITCHME.yaml` file in the root directory of your repository. Using the standard GitPitch URL these `PITCHME` files can be accessed by the server on any `branch` within your repo and turned into a slideshow presentation as follows:

```
https://gitpitch.com/user/repo/branch
```

### Single Repo - Multiple Presentations - Shared Assets

Sometimes you may find yourself wanting to build a series of related presentations within a single branch. Collectively these presentations may share common assets such as [images](Image-Slides), [backgrounds](Background-Setting), and even [custom CSS](Slideshow-Custom-CSS) styling. The management of these assets can be a lot easier when there is only a single copy of each asset and that asset is maintained within the dedicated branch for your presentations.

GitPitch provides a simple mechanism that allows you to tell the server to look for the `PITCHME.md` and optionally a `PITCHME.yaml` file in a custom sub-directory within your repository. This gives you the ability to create multiple presentations within a single branch using a sub-directory for the unique content of each presentation.

For example, the following file hierarchy demonstrates an example layout within a single Git repo where 3 different slideshow presentations are being managed:

![HIERARCHY](images/multi-hierarchy.png)

In this example, the presentations `talk-1`, `talk-2`, and `talk-3` are sharing a common set of assets found in the `assets` directory.

Using the `p` query parameter on a slideshow URL you can specify which presentation to render. For example, the render the `talk-1` presentation use the following URL:

```
https://gitpitch.com/user/repo/branch?p=talk-1
```

To render the `talk-3` presentation simply update the value of the `p` query parameter on the URL:

```
https://gitpitch.com/user/repo/branch?p=talk-3
```

If the `p` query parameter is not specified or left blank then the GitPitch server will revert to its default rendering rules looking for the `PITCHME` files in the root directory of the repo.

