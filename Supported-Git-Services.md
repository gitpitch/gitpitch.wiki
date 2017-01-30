[[images/gp-banner.jpg]]

By default, the GitPitch server hosted on [GitPitch.com](https://gitpitch.com) is configured to communicate with the following **GRS** (Git Repository Services):

- [GitHub.com](https://github.com)
- [GitLab.com](https://gitlab.com)
- [Bitbucket.org](https://bitbucket.org)

By default,[GitPitch.com](https://gitpitch.com) communicates with [GitHub.com](https://github.com).

To switch to a specific **GRS** service on GitPitch you have two choices:

  1. Use the built-in switching menu found in the bottom-left corner of every slideshow presentation page:

  [[images/gp-grs-switching.png]]

  As soon as you make a **GRS** selection in this menu your GitPitch slideshow presentation page will automatically start communicating with the chosen **GRS**.

  2. Or manually add the `grs` query parameter on the URL:

  ```
  https://gitpitch.com/user/repo/branch?grs=service
  ```

  Where `service` has a value of `github`, `gitlab`, or `bitbucket`.

Note, if you [deploy your own GitPitch server](Server-Deploy-Instructions) you change the default **GRS** service on your server.