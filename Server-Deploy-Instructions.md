> Learn about [GitPitch Enterprise](https://gitpitch.com/docs/about/enterprise) - The Markdown Presentation Service Delivered using Docker for seamless integration with self-hosted Git servers.

The GitPitch server is a [Play Framework 2.5.x](https://playframework.com/) Web application. For a detailed description of the steps required to deploy the GitPitch server into production see the [Using Play in Production](https://playframework.com/documentation/2.5.x/Production) documentation.

For a brief overview of what's involved when deploying your own GitPitch server see the following:

### Step 0. Build Prerequisites

The Play Framework requires Java 1.8. To verify that you have the required JDK/JRE installed, please run the following commands:

```
javac -version

java -version
```

To build the GitPitch server you will need the [sbt build tool](http://www.scala-sbt.org/), the default Scala and Java build tool for Play Framework applications. If you do not have `sbt` installed on your local system, please go ahead and [install it now](http://www.scala-sbt.org/). It's **important to update to the latest version** of this sbt build tool. Older versions may not work.

### Step 1. Build Production Bundle

The first step involves the creation of the `production` bundle. 

```
git clone https://github.com/gitpitch/gitpitch.git
```

To build a distribution bundle for the GitPitch server in a `production environment` do the following within your cloned repo:

```
sbt dist
```

A self-contained release bundle for the GitPitch server can then be found here:

```
target/universal/server-{release}.zip
```

### Step 2. Create Production Config

In order to deploy the GitPitch server in a `production` environment you will need to provide a custom configuration for your production server. We recommend starting with a `production.conf` configuration file by creating a copy of the `default` configuration file which is found here:

```
cp conf/application.conf /path/to/custom/production.conf
```

The remainder of this chapter assumes you are now working with the following custom configuration file:

```
/path/to/custom/production.conf
```

Once you have created your custom `production.conf` you will need to make the following changes to that configuration:

1. Update the **Allowed Hosts Filter Configuration**

  Add the `hostname` or `IP` for your host to the `hosts.allowed` configuration property:

  ```
  hosts {
      allowed = ["localhost", "127.0.0.1", ".local", "YOUR-HOST-OR-IP:9000"] 
  }
  ```

2. Update **GitPitch Custom Configuration**

   Add the `hostname` or `IP` for your host to the `gitpitch.hostname` property:

   ```
   gitpitch {
     hostname = "YOUR-HOST-OR-IP:9000"
   }
   ```

3. Update **GitPitch Git Repo Services Configuration**

   Enabled or disable (delete) the GRS configuration to match the Git services you plan to use with your GitPitch server installation. See the description in [Git Repo Services](https://github.com/gitpitch/gitpitch/wiki/Git-Repo-Services) for further details regarding default and custom configuration.

   ```
    git {
    	repo {
    		services = [

    			{
    				name = "GitHub"
    				type = "github"
    				site = "https://github.com/"
    				apibase = "https://api.github.com/"
    				apitoken = "token YOUR-GITHUB-ACCESS-TOKEN-HERE"
    				apitokenheader = "Authorization"
    				rawbase = "https://raw.githubusercontent.com/"
    				default = "true"
    			} {
    				name = "GitLab"
    				type = "gitlab"
    				site = "https://gitlab.com/"
    				apibase = "https://gitlab.com/api/v3/"
    				apitoken = "YOUR-GITLAB-ACCESS-TOKEN-HERE"
    				apitokenheader = "PRIVATE-TOKEN"
    				rawbase = "https://gitlab.com/"
    				default = "false"
    			} {
    				name = "Bitbucket"
    				type = "bitbucket"
    				site = "https://bitbucket.org/"
    				apibase = "https://api.bitbucket.org/2.0/"
    				apitoken = "YOUR-BITBUCKET-ACCESS-TOKEN-HERE"
    				apitokenheader = "Authorization"
    				rawbase = "https://bitbucket.org/"
    				default = "false"
    			} {
    				name = "Gitea"
    				type = "gitea"
    				site = "https://gitea.io"
    				apibase = "http://localhost:3000/api/v1/"
    				apibase = "https://try.gitea.io/api/v1/"
    				// apitoken    = "token YOUR-GITEA-APP-TOKEN-HERE"
    				apitokenheader = "Authorization"
    				rawbase = "http://localhost:3000/"
    				default = "false"
    			} {
    				name = "Gogs"
    				type = "gogs"
    				site = "https://gogs.io"
    				apibase = "http://localhost:3000/api/v1/"
    				apitoken = "token YOUR-GOGS-APP-TOKEN-HERE"
    				apitokenheader = "Authorization"
    				rawbase = "http://localhost:3000/"
    				rawbase = "https://try.gogs.io/"
    				default = "false"
    			} {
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
   ```
   
   Important: Remember to update the `apitoken` keys for each **GRS** you are using.   

4. Update **Play Secret Key Configuration**

   You must first [generate a secret key](https://playframework.com/documentation/2.5.x/Deploying) and then use that key in your custom configuration:

   ```
   play.crypto.secret = "YOUR-GENERATED-SECRET-KEY"
   ```


5. Install & Update **Decktape Dependency Configuration**

   The GitPitch server depends on the [decktape library](https://github.com/astefanutti/decktape) for printing presentations to PDF. In order to enable printing in your server installation you must do the following:

   1. Install decktape on your server per [these installation instructions](https://github.com/astefanutti/decktape)
   2. Update the `decktape` configuration in `/path/to/custom/production.conf`

   Note, by default the `decktape` configuration property looks as follows:

   ```
   #
   # Absolute path to decktape executable.
   #
   gitpitch {
       decktape {
           home = "/usr/local/bin/decktape"
       }
   }
   ```

   Update the value of this property to match the location where you have installed `decktape` on your server. You **must specify** an absolute path for this property value.

6. Install **Zip Utility Runtime Dependency**

   The GitPitch server depends on the available of the `zip` command line utility at runtime. Please ensure this utility is installed on your local server and ensure that the `zip` executable is on the path in your environment. 

### Step 3. Launch Production Server

Once you have completed updated your custom `production.conf` configuration you are ready to launch your GitPitch server using the `server-{release}.zip` created in Step 1. 

```
unzip target/universal/server-{release}.zip
cd server-{release}
bin/server-{release} -Dconfig.file=/path/to/custom/production.conf
```

For further details on production deployment, including deploying behind front end HTTP servers and using HTTPS, see the [Using Play in Production](https://playframework.com/documentation/2.5.x/Production) documentation.
 




