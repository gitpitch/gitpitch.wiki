[[images/gp-banner.jpg]]

The GitPitch server is a [Play Framework 2.5.x](https://playframework.com/) Web application open-sourced under an MIT License. This means you can clone, fork, and modify the source or simply build and test the server on your local machine.

### Build Prerequisites

Play requires Java 1.8. To check that you have the latest JDK, please run:

```
java -version
```

To build the GitPitch server you will need the [sbt build tool](http://www.scala-sbt.org/), the default Scala and Java build tool for Play Framework applications. If you do not have `sbt` installed on your local system, please go ahead and [install it now](http://www.scala-sbt.org/).

### Build and Launch from Source

First create a copy of the GitPitch repo by cloning it to your local drive:

```
git clone https://github.com/gitpitch/gitpitch.git
```

By default, the `sbt` build tool will look for a build configuration file called `build.sbt` in the root directory of the project. This file is provided within the GitPitch repo.

Make sure you have changed directory into the GitPitch repository that you just created when you cloned the repo. Then to build and launch the GitPitch server in `development mode` do the following:

```
sbt run
``` 

If this is the first time you have built the GitPitch server this could take a few minutes as the build must resolve and download all dependencies. Once the build has completed and the server has been successfully launched you can test it by attempting to open the [GitPitch Kitchen Sink](https://gitpitch.com/gitpitch/kitchen-sink) slideshow presentation in your browser as follows:

```
http://localhost:9000/gitpitch/kitchen-sink
```

You can open any the GitPitch slideshow presentation for any GitHub, GitLab or Bitbucket project through your local server using the following URL pattern in your browser:

```
http://localhost:9000/user/repo/branch
```

Where `user`, `repo`, and `branch` correspond to a valid Git repository. If `branch` is not specified, the server defaults to looking in the `master` branch for the `repo` indicated to find the `PITCHME.md` and `PITCHME.yaml` files.

### Build Production Bundle

To build a distribution bundle for the GitPitch server in a `production environment` do the following:

```
sbt dist
```

A self-contained release bundle for the GitPitch server can then be found here:

```
target/universal/server-{release}.zip
```

Additional details regarding Play application deployment for production environments can be found [here](Server-Deploy-Instructions).

