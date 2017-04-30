[[images/gp-banner.jpg]]

<a name="slideshow" />

## Slideshow Caching

In order to provide responsive service GitPitch utilizes two distinct levels of caching when generating and serving up slideshow presentations:

1. Slideshow presentations on the `master` branch are cached for up to 180 seconds
1. Slideshow presentations on any `feature` branch are cached for up to 20 seconds

If your slideshow presentation does not appear to be reflecting your latest changes it is most likely a consequence of this GitPitch caching policy.

This caching policy encourages and supports prototyping and development in `feature` branches within your Git repo. It also acknowledges the convention that `master` branch within any Git repo is typically the `stable` branch, where changes are made much less frequently.

<a name="pdf" />

## PDF Caching

GitPitch supports the printing of GitPitch slideshow presentations as PDF documents. See the [Slideshow Printing](Slideshow-Printing) page for further details. As generating PDF is an expensive operation on the GitPitch server, each PDF for a presentation on the `master` branch is cached on the server for up to 20 minutes.

A PDF for a presentation on a `feature branch` is cached for just 20 seconds. So using `feature branches` is recommended for development and testing purposes.


<a name="offline" />

## Offline Caching

GitPitch supports the downloading of GitPitch slideshow presentations as zip archive files. See the [Slideshow Offline](Slideshow-Offline) page for further details. As generating offline zip archive files is an expensive operation on the GitPitch server, each zip file for a presentation on the `master` branch is cached on the server for up to 20 minutes.

An offline zip archive for a presentation on a `feature branch` is cached for just 20 seconds. So using `feature branches` is recommended for development and testing purposes.