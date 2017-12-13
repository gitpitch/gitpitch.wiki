[[images/gp-banner.jpg]]

GitPitch is both an open-source project and a hosted service on [gitpitch.com](https://gitpitch.com). If you have a *GitHub*, *GitLab*, *Bitbucket*, *try.Gitea.io*, or *try.Gogs.io* account then [gitpitch.com](https://gitpitch.com) can immediately turn your `PITCHME.md` markdown into an online or offline slideshow presentation.

However, if you or your organization uses an internal, hosted [Gitea Server](https://gitea.io) you can still use GitPitch by installing your own local GitPitch server and configuring it to have access to your **Gitea Server** instance.

> Due to [breaking changes](https://github.com/go-gitea/gitea/releases/tag/v1.3.0) introduced on the Gitea 1.3.0 API, GitPitch no longer supports older versions of Gitea. Only Gitea 1.3.x servers are now compatible with GitPitch.

Simply follow the step-by-step [GitPitch Server Deploy Instructions](Server-Deploy-Instructions) to get your local GitPitch server up and running.