For fishfood, we follow a fairly manual process and don't worry excessively about breaking things or making old versions available. We want to automate this and make it more robust.

1. [Tag the release](https://github.com/GoogleCloudPlatform/gcloud-eclipse-tools/releases/new) in github. This is just for source code. We don't publish the binaries or update site from Github.
1. In your local client, checkout the master branch:
     `git checkout master`
1. Sync with origin/master:
         `git pull`
1. Checkout a release branch: `git checkout -b <this_release_name>`. Release name can be the same as the tag used in step 1.
1. Use `git status` to verify there are no local changes. Make sure you see "nothing to commit, working directory clean".
1. Build the binary with
   ```
mvn -Doauth.client.id=<OAuth client ID> -Doauth.client.secret=<OAuth client secret> -Dga.tracking.id=<Analytics tracking ID> clean install
   ```
   * For the details about the system properties, see Section [Compile Time Constant Injection](https://github.com/GoogleCloudPlatform/gcloud-eclipse-tools/wiki/Cloud-Tools-for-Eclipse-Release-Instructions#compile-time-constant-injection).

1. Login into the [cloud console in a browser](https://console.developers.google.com) and open the gcloud-for-eclipse-testing project.
1. Open cloud-storage.
1. Open gcloud-for-eclipse-testing
1. Replace all the files and folders you find there with the ones you just built. You need to upload

    *     gcp-repo/target/category.xml
    *     gcp-repo/target/google-cloud-plugin-eclipse.repo-0.1.0-SNAPSHOT.zip
    *     gcp-repo/target/repository/artifacts.jar
    *     gcp-repo/target/repository/content.jar
    *     gcp-repo/target/repository/features
    *     gcp-repo/target/repository/plugins

  Note that all of these go into the gcloud-for-eclipse-testing bucket. Nothing goes into gcloud-for-eclipse-testing/repository

1. Check the Share Publicly link for each of these files, including those inside gcp-repo/target/repository/features and gcp-repo/target/repository/plugins
1. Find a version of Eclipse with the old version installed and Help > Check for Updates to verify the new version is found.
1. Make sure you can install from the update site into a clean instance of Eclipse for Java EE. 

## Compile-time Constant Injection

We plug a few constants into code at compile-time.  We do this to avoid
hard-coding these values and hamper their public visibilty.

| Constant                     | Bundle        | System Property       |
| ---------------------------- | ------------- | --------------------- |
| OAuth client ID              | login         | `oauth.client.id`     |
| OAuth client secret          | login         | `oauth.client.secret` |
| Google Analytics Tracking ID | usagetracking | `ga.tracking.id`      |

The Java classes that hold these constant values are auto-generated
from template Java source files, using [templating-maven-plugin]
(http://www.mojohaus.org/templating-maven-plugin/).  The values are
populated from system properties in the auto-gen process. That is, for
example, `mvn -Doauth.client.id=id1234 templating:filter-sources` or
`mvn -Doauth.client.id=id1234 package` will result in injecting `id1234`
as an OAuth client ID.

### Injecting Constants for Debugging

You can also easily inject values for an Eclipse debug session, since Eclipse
auto-generates the Java classes (if configured to do auto-build).  Providing
relevant system properties when launching a dev instance of Eclipse and deleting
a file to re-generate will do the job.


    