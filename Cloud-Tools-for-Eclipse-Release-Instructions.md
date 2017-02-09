Currently, we follow a fairly manual process. We want to automate this and make it more robust.

1. [Tag the release](https://github.com/GoogleCloudPlatform/gcloud-eclipse-tools/releases/new) in github. This is just for source code. We don't publish the binaries or update site from Github. 
1. In your local client, checkout the master branch:
     `git checkout master`
1. Sync with origin/master:
         `git pull`
1. Checkout a release branch: `git checkout -b <this_release_name>`. Release name can be the same as the tag used in step 1.
1. Use `git status` to verify there are no local changes. Make sure you see "nothing to commit, working directory clean".
1. Push the release branch to github:
          `git push origin <this_release_name>`
   * If you have the tag with the same name locally that you created earlier, git will complain with an error `error: src refspec <some_name> matches more than one`. In that case, delete the local tag with `git tag -d <same_tag_name>` first.
1. Build the binary with
   ```
    mvn -Doauth.client.id=<OAuth client ID> \
        -Doauth.client.secret=<OAuth client secret> \
        -Dga.tracking.id=<Analytics tracking ID> \
        clean install
   ```
   * Close any open Eclipse instance in case its auto-build interferes with the Maven build.
   * Builds are much faster and less flaky on Linux than other platforms.
   * For the details about the system properties above, see Section [Compile Time Constant Injection](https://github.com/GoogleCloudPlatform/gcloud-eclipse-tools/wiki/Cloud-Tools-for-Eclipse-Release-Instructions#compile-time-constant-injection).

1. Run `gcloud auth login` in a terminal and login with your google.com credentials. 
1. `gcloud config set project google.com:gcloud-for-eclipse-testing`
1. Delete everything in the gcloud-for-eclipse-testing bucket.

    ```
    gsutil -m rm gs://gcloud-for-eclipse-testing/**
    ```
1. With gsutil upload the following files and folders you just built into the gcloud-for-eclipse-testing bucket in the the [gcloud-for-eclipse-testing project](https://pantheon.corp.google.com/storage/browser/gcloud-for-eclipse-testing/?project=google.com:gcloud-for-eclipse-testing):
    ```
    gsutil cp gcp-repo/metadata.product gs://gcloud-for-eclipse-testing
    gsutil cp gcp-repo/metadata.p2.inf gs://gcloud-for-eclipse-testing
    gsutil cp gcp-repo/target/repository/index.html gs://gcloud-for-eclipse-testing
    gsutil cp gcp-repo/target/repository/artifacts.jar gs://gcloud-for-eclipse-testing
    gsutil cp gcp-repo/target/repository/content.jar gs://gcloud-for-eclipse-testing
    gsutil -m cp -r gcp-repo/target/repository/features gs://gcloud-for-eclipse-testing
    gsutil -m cp -r gcp-repo/target/repository/plugins gs://gcloud-for-eclipse-testing
    ```

1. (Optional) If you want to send out a testing link before signing the binaries you can share these files publicly and send the public link to trusted testers or team members.
     ```
     gsutil -m acl ch -r -u AllUsers:R gs://gcloud-for-eclipse-testing 
     ```
 
1. Grant kokoro read permissions to your newly uploaded files:
     ```
     gsutil -m acl ch -r -u kokoro-dedicated@system.gserviceaccount.com:READ gs://gcloud-for-eclipse-testing
     ```

1. Run [kokoro](https://kokoro.corp.google.com/job/google-cloud-eclipse/job/ubuntu/job/release/) "Build with parameters" on the google-cloud-eclipse project using your release branch.

1. Run `release/release_after_kokoro.sh`. (You need to set `$ECLIPSE_HOME` to your local Eclipse installation directory to run it.)
  * When asked to enter the Kokoro GCS bucket URL, copy and paste the URL of the GCS bucket link found on the Kokoro build page.
  * For the details about what the script does, consult the section [Steps Covered by `release/release_after_kokoro.sh`](https://github.com/GoogleCloudPlatform/google-cloud-eclipse/wiki/Cloud-Tools-for-Eclipse-Release-Instructions#steps-covered-by-releaserelease_after_kokorosh).

1. Verify that you can install the plugin into Eclipse from the public link. This looks like https://storage.googleapis.com/cloud-tools-for-eclipse/*version*/. Links that begin with https://storage.cloud.google.com/ do not work. 
1. Update Lorry.
  1. Search for "google-cloud-eclipse".
  1. Clone the approved version of the link.
     * If it's a beta release, update the /eclipse/google-cloud-eclipse/beta URL to point to the new version.
     * If it's a stable release, update the /eclipse/google-cloud-eclipse/stable URL to point to the new version.
  1. Update the target in the cloned entry.

1. Send the direct URL of the update site and the URL of the newly created Lorry entry to the teammate who will follow the [qualification process](https://github.com/GoogleCloudPlatform/google-cloud-eclipse/wiki/Test-Plan). Assuming no serious bugs are uncovered during testing, this teammate should approve the Lorry entry. 
1. Find a version of Eclipse with the old version installed and Help > Check for Updates to verify the new version is found.
1. Make sure you can install from the update site into a clean instance of Eclipse. 

## Steps Covered by `release/release_after_kokoro.sh`
  1. Assuming the build completes successfully, follow the link to the GCS bucket where kokoro stored the signed artifacts. The URL will look something like https://console.cloud.google.com/storage/browser/signedjars/staging/prod/google-cloud-eclipse/ubuntu/release/63/20161117-071805 though the numbers will change.

  1. Use gsutil to copy that bucket to a directory named `signed` on your local workstation (be sure to replace the URI in the example below):
     ```
     mkdir signed
     cd signed
     gsutil -m cp -R gs://signedjars/staging/prod/google-cloud-eclipse/ubuntu/release/63/20161117-071805/gfile/signed/* .
     ```

  1. Verify the OAuth client ID, OAuth client secret, and Analytics tracking ID are burned into the jar you downloaded:
     ```
     javap -private -classpath plugins/com.google.cloud.tools.eclipse.login_0.1.0.*.jar -constants com.google.cloud.tools.eclipse.login.Constants
     javap -classpath plugins/com.google.cloud.tools.eclipse.usagetracker_0.1.0.*.jar -constants com.google.cloud.tools.eclipse.usagetracker.Constants
     ````

  1. Run Eclipse p2 _Features and Bundles Publisher_ from the command line to generate a new `artifacts.jar` and a new `content.jar`. E.g.
     ```
     "/Applications/Eclipse Mars.app/Contents/MacOS/eclipse" -nosplash -consolelog \
     -application org.eclipse.equinox.p2.publisher.FeaturesAndBundlesPublisher \
     -metadataRepositoryName 'Google Cloud Tools for Eclipse' \
     -metadataRepository file:/Users/elharo/finished/repository \
     -artifactRepositoryName 'Google Cloud Tools for Eclipse' \
     -artifactRepository file:/Users/elharo/finished/repository \
     -source /Users/elharo/signed \
     -publishArtifacts \
     -compress
     ```

    Note: `/Users/elharo/finished/repository` is not `gcp-repo/target/repository` or `eclipse/ide-target-platform/target/repository` you built. The _Publisher_ will create a new repository in this directory.

    Note: you must use full paths for `-metadataRepository`, `-artifactRepository`, and `-source`. `-metadataRepository` and `-artifactRepository` take a file URL, while `-source` uses only a path.

  1. Copy _metadata.product_ and _metadata.p2.inf_ into your home directory, but make sure _metadata.p2.inf_ is renamed to _p2.inf_:
      ```
      gsutil cp gs://gcloud-for-eclipse-testing/metadata.product ..
      gsutil cp gs://gcloud-for-eclipse-testing/metadata.p2.inf ../p2.inf
      ```

  1. Run the Eclipse p2 _Product Publisher_ to add our custom p2 metadata to the repository.
     ```
     "/Applications/Eclipse Mars.app/Contents/MacOS/eclipse" \
     -nosplash -console -consolelog \
     -application org.eclipse.equinox.p2.publisher.ProductPublisher \
     -metadataRepository file:/Users/elharo/finished/repository \
     -productFile file:/Users/elharo/metadata.product \
     -flavor tooling \
     -append \
     -compress
     ```

  1. Upload your newly-created `artifacts.jar` and `content.jar`, with the `features` and `plugins` directories from your local `/Users/elharo/finished/repository` directory (or whatever argument you gave for `-artifactRepository`) into a versioned directory (e.g. 1.0-beta-6) in the `gs://cloud-tools-for-eclipse` bucket.
     ```
     gsutil cp artifacts.jar content.jar gs://cloud-tools-for-eclipse/*version*/
     gsutil -m cp -R features plugins gs://cloud-tools-for-eclipse/*version*/
     ```

  1. Upload `index.html` from the `signed` directory into the same `gs://cloud-tools-for-eclipse` bucket.
     ```
     gsutil cp index.html gs://cloud-tools-for-eclipse/*version*/
     ```

  1. Give the world read permissions to these files:
     ```
     gsutil -m acl ch -r -u AllUsers:R gs://cloud-tools-for-eclipse/*version*
     ```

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