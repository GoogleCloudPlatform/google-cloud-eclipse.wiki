#Install the Cloud SDK
1. If not already installed, install the [Google Cloud SDK](https://cloud.google.com/sdk/). You need version 131 or later. (Use `gcloud -v` to check the installed version. If it's pre-131 run `gcloud components update`.) 
2. If not previously installed, install the app-engine-java components 1.9.44 or later into the Cloud SDK:
    `$ gcloud components install app-engine-java`

#Install the Cloud Tools for Eclipse

1. Launch the [Eclipse IDE for Java EE Developers 4.5](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/mars2) or later.
2. _Help > Install New Software_...
3. Click _Add_ button to the right of the _Work with:_ field.
4. Paste the URL of the update site 
https://dl.google.com/eclipse/google-cloud-eclipse/beta/ into the Location field. 
5. Type a name of your choice into the name field.
6. Click OK.
7. Click the checkbox by "Cloud Tools for Eclipse."
8. Ensure _Contact all update sites during the install to find required software_ is checked.
8. Click Next.
9. Accept the license agreement.
10. Click Finish.

[[images/addrepository.png]]

You'll be warned that [the plug-in is unsigned](https://github.com/GoogleCloudPlatform/gcloud-eclipse-tools/issues/89). Say OK. 

> **Warning**: The word *project* is overloaded in what follows. Two kinds of 
> projects are discussed here: 
> * An *Eclipse Project*, including an Eclipse App Engine Project, comprises 
>   the code on your local development workstation. It has facets and is created inside Eclipse.
> * An *App Engine Project* is the deployed server side project running on the Google Cloud Platform. It is created in the Cloud Console, and supplies a project ID.
