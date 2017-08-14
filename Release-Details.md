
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
from template Java source files, using the
[templating-maven-plugin](http://www.mojohaus.org/templating-maven-plugin/).  The values are
populated from system properties in the auto-gen process. That is, for
example, `mvn -Doauth.client.id=id1234 templating:filter-sources` or
`mvn -Doauth.client.id=id1234 package` will result in injecting `id1234`
as an OAuth client ID.