### Preparation

1. Update the version number in these three files. Commit/push/review/merge.
   ```
   features/com.google.cloud.tools.eclipse.suite.e45.feature/pom.xml
   features/com.google.cloud.tools.eclipse.suite.e45.feature/feature.xml
   gcp-repo/metadata.product
   ```
   - See [#2208](https://github.com/GoogleCloudPlatform/google-cloud-eclipse/pull/2208) for an example of the necessary changes.
   - Make sure to delete the branch after merging, both locally and remotely, to avoid potential branch/tag naming conflicts.
1. [Tag the repo](https://github.com/GoogleCloudPlatform/gcloud-eclipse-tools/releases/new) in GitHub. The tag name should be something like "v1.6.1A".
   * This tag snapshots the current code state of the repo. We will build a release against this code state marked by this tag.
   * When needed to rebuild with new code states (with possible fixes), go "v1.6.1B", "v1.6.1C", and so forth.

### Build

1. Trigger a release build on the command-line internally.
   * For the exact command, see the comment of the Kokoro job config: `devtools/kokoro/config/prod/google-cloud-eclipse/ubuntu/new_release.cfg`
   * This launches two Kokoro builds in succession. If everything goes OK, you will get two success email notifications. (It will take at least 30 minutes.) If something goes wrong, check logs ([[First Build]](https://kokoro.corp.google.com/job/google-cloud-eclipse/job/ubuntu/job/new_release/) / [[Second Build]](https://kokoro.corp.google.com/job/google-cloud-eclipse/job/ubuntu/job/jar_signing/)) and build again.
   * It is OK to trigger multiple builds concurrently (usually unnecessary).

### Post Build

1. Once you receive the second success email notification with the title "_[Kokoro] SUCCESS: google-cloud-eclipse/ubuntu/jar_signing_"), copy the built repo into a permanent location.
   1. Verify the email title is about the "_jar_signing_" build, not the "new_release" build.
   1. Take note of the GCS bucket location in the email. (You can always get the link later through the [UI](https://kokoro.corp.google.com/job/google-cloud-eclipse/job/ubuntu/job/jar_release/).)
   1. Clear the target location, if necessary. Be careful not to delete already live repos.
   ```
   gsutil -m rm gs://cloud-tools-for-eclipse/<version e.g., 1.2.3>/**
   ```
   1. Copy the repo. Be careful not to overwrite already live repos.
   ```
   # Replace <build #> and <timestamp> to point to the built repo.
   gsutil -m cp -R \
     gs://kokoro-ct4e-release/prod/google-cloud-eclipse/ubuntu/jar_signing/<build #>/<timestampe>/* \
     gs://cloud-tools-for-eclipse/<version e.g., 1.2.3>
   ```
1. Verify that you can install the plugin into Eclipse. Update site URL: `https://storage.googleapis.com/cloud-tools-for-eclipse/<version, e.g., 1.2.3>/`.
   * Links that begin with `https://storage.cloud.google.com/` do not work.
1. Create a Lorry entry.
   1. Search for "google-cloud-eclipse".
   1. Clone the approved version of the most recent *stable* link.
   1. Update the target in the cloned entry.
   1. Update the embargo date too. Generally, Mon-Thu between 10AM and 3PM.
1. Send 1) the direct URL of the update site; and 2) the URL of the newly created Lorry entry to the teammate who will follow the [qualification process](https://github.com/GoogleCloudPlatform/google-cloud-eclipse/wiki/Test-Plan).
   - Assuming no serious bugs are uncovered during testing, this teammate should approve the Lorry entry.
1. Verify you can install the new release:
   - On Eclipse with the old version installed, do _Help_ > _Check for Updates_.
   - On a clean instance of Eclipse, install from the official stable URL: https://dl.google.com/dl/eclipse/google-cloud-eclipse/stable/