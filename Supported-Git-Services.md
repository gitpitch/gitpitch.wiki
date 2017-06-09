[[images/gp-banner.jpg]]

The GitPitch server hosted on [GitPitch.com](https://gitpitch.com) is capable of communicating with the following **GRS** (Git Repository Services):

- [GitHub.com](https://github.com)
- [GitLab.com](https://gitlab.com)
- [Bitbucket.org](https://bitbucket.org)
- [Gitea.io](https://try.gitea.io)
- [Gogs.io](https://try.gogs.io)

By default, the [GitPitch.com](https://gitpitch.com) server is configured to communicate with [GitHub.com](https://github.com).

In order to tell the GitPitch server to communicate with a specific **GRS** service (where a presentation **PITCHME.md** resides) you have two choices:

  2. Manually specify a `grs` query parameter on your presentation URL:

  ```
  https://gitpitch.com/user/repo/branch?grs=service
  ```

  Where `service` has a value of `github`, `gitlab`, or `bitbucket`.

  2. Alternatively, use the built-in switching menu found in the bottom-left corner of every slideshow presentation page:

  [[images/gp-grs-switching.png]]

  As soon as you make a **GRS** selection in this menu your GitPitch slideshow presentation page will automatically start communicating with the chosen **GRS**.



Note, if you [deploy your own GitPitch server](Server-Deploy-Instructions) you change the default **GRS** service on your server.