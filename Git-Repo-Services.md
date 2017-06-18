[[images/gp-banner.jpg]]

By default, the GitPitch server hosted on [GitPitch.com](https://gitpitch.com) is configured to communicate with the following **GRS** (Git Repository Services):

- [GitHub.com](https://github.com)
- [GitLab.com](https://gitlab.com)
- [Bitbucket.org](https://bitbucket.org)
- [Gitea.io](https://try.gitea.io)
- [Gogs.io](https://try.gogs.io)
- [GitBucket](https://github.com/gitbucket/gitbucket)

To switch between these **GRS** services on GitPitch simply use the built-in switching menu found in the bottom-left corner of every slideshow presentation page:

[[images/gp-grs-switching.png]]

As soon as you make a **GRS** selection in this menu your GitPitch slideshow presentation page will automatically start communicating with the chosen **GRS**.

#### Git Repository Service Configuration 

If you host your own GitPitch server you can customize the *GRS* configuration to suit your particular needs. The `conf/application.conf` file is used to configure key meta-data identifying each active Git repository service on a GitPitch server. The default configuration on [GitPitch.com](https://gitpitch.com) looks as follows:

```
gitpitch {
  git {
    repo {
        services = [

            {
                name        = "GitHub"
                type        = "github"
                site        = "https://github.com/"
                apibase     = "https://api.github.com/"
                // apitoken    = "token YOUR-GITHUB-ACCESS-TOKEN-HERE"
                apitokenheader    = "Authorization"
                rawbase     = "https://raw.githubusercontent.com/"
                default     = "true"
            }
            {
                name        = "GitLab"
                type        = "gitlab"
                site        = "https://gitlab.com/"
                apibase     = "https://gitlab.com/api/v3/"
                // apitoken    = "YOUR-GITLAB-ACCESS-TOKEN-HERE"
                apitokenheader    = "PRIVATE-TOKEN"
                rawbase     = "https://gitlab.com/"
                default     = "false"
            }
            {
                name        = "Bitbucket"
                type        = "bitbucket"
                site        = "https://bitbucket.org/"
                apibase     = "https://api.bitbucket.org/2.0/"
                // apitoken    = "YOUR-BITBUCKET-ACCESS-TOKEN-HERE"
                apitokenheader    = "Authorization"
                rawbase     = "https://bitbucket.org/"
                default     = "false"
            }
            {
                name        = "Gitea"
                type        = "gitea"
                site        = "https://gitea.io"
                apibase     = "http://localhost:3000/api/v1/"
                apibase     = "https://try.gitea.io/api/v1/"
                // apitoken    = "token YOUR-GITEA-APP-TOKEN-HERE"
                apitokenheader    = "Authorization"
                rawbase     = "http://localhost:3000/"
                default     = "false"
            }
            {
                name        = "Gogs"
                type        = "gogs"
                site        = "https://gogs.io"
                apibase     = "http://localhost:3000/api/v1/"
                apitoken    = "token YOUR-GOGS-APP-TOKEN-HERE"
                apitokenheader    = "Authorization"
                rawbase     = "http://localhost:3000/"
                rawbase     = "https://try.gogs.io/"
                default     = "false"
            }
            {
                name = "GitBucket"
                type = "gitbucket"
                site = "http://localhost:8080/"
                apibase = "http://localhost:8080/api/v3/"
                // apitoken = "token your-gitbucket-access-token-here"
                apitokenheader = "Authorization"
                rawbase = "http://localhost:8080/"
                default = "false"
            }
        ]
    }
  }
}
```

Please note the following:

1. The `apitoken` for each **GRS** property is commented out in the configuration snippet above. If you launch your own GitPitch server instance make sure you add your private authentication tokens for each **GRS** as appropriate.

1. You can use custom configuration for these **GRS** services if you want to direct your own GitPitch server instance to communicate with **GRS** hosted at custom URLs, for example, with a private GitLab server. 

1. Your custom configuration must specify at least one **GRS** service. 

1. The configuration snippet above indicates **GitHub** as the default **GRS** service on [GitPitch.com](https://gitpitch.com). If you launch your own GitPitch server instance you can set your own default **GRS** as appropriate.
