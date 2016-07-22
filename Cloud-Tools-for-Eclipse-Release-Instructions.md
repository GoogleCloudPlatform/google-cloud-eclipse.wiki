For fishfood, we follow a fairly manual process, and don't worry excessively about breaking things or making old versions available We'll want to automate this and make it more robust.

1. Tag the release in github.
1. Make sure you're synced up to head, checkout a release branch, and `mvn clean install`. 
1. Login into the cloud console in a browser and open the gcloud-for-eclipse-testing project.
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

1. Find a version of Eclipse with the old version installed and Help > Check for Updates to verify the new version is found.
1. Make sure you can install from the update site into a clean instance of Eclipse for Java EE. 




    