#Install the Cloud SDK
1. If not already installed, install the [Google Cloud SDK](https://cloud.google.com/sdk/). You need version 133 or later. (Use `gcloud -v` to check the installed version. If it's pre-133 run `gcloud components update`.) 
2. If not previously installed, install the app-engine-java components 1.9.44 or later into the Cloud SDK:
    `$ gcloud components install app-engine-java`

#Install the Cloud Tools for Eclipse

1. Launch the [Eclipse IDE 4.5](https://eclipse.org/downloads/packages/release/Mars/2) or later.
2. _Help > Install New Software_...
3. Paste the URL of the update site 
**htt<span></span>ps://dl.google.com/eclipse/google-cloud-eclipse/beta/** into the _Work with:_ field and hit _Enter_. Eclipse will fetch a list of the remote repository contents.
4. Click the checkbox by "_Cloud Tools for Eclipse_."
5. Ensure _Contact all update sites during the install to find required software_ is checked.
6. Click _Next_.
7. Accept the license agreement.
8. Click _Finish_.

[[images/addrepository.png]]

Depending on what other packages are already installed in your version of Eclipse, you may or may not be warned that ["You are installing software that contains unsigned content. The authenticity or validity of this software cannot be established."](https://github.com/GoogleCloudPlatform/gcloud-eclipse-tools/issues/1017) Say OK. 
