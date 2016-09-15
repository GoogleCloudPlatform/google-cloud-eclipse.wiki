## Install the Plug-in

0. If not already installed, install the [Google Cloud SDK](https://cloud.google.com/sdk/). 
0. If not previously installed, install the app-engine-java components into the gcloud SDK:
    `$ gcloud components install app-engine-java`
1. Launch the [Eclipse IDE for Java EE Developers 4.5](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/mars2) or later.
2. _Help > Install New Software_...
3. Click _Add_ button to the right of the _Work with:_ field.
4. Paste the URL of the update site 
https://storage.googleapis.com/gcloud-for-eclipse-testing/ into the Location field. 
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

## Create a New Eclipse App Engine Project

1. File > New > Project...

    [[images/newproject.png]]

2. In the filter box type "goo"
3. You should see two wizards, "Google App Engine Standard Java Project" and "Maven-based Google App Engine Standard Java Project". Select the first and click Next.

    [[images/selectawizard.png]]

4. Type a name for the project and (optionally) a Java package.
5. Click Finish. 

A project is created inside Eclipse which can be edited in the usual way. For example, 
try editing HelloAppEngine.java inside src/main/java so that it generates HTML instead of plain text. 

### Maven Project Creation Flow

  If instead you choose to create a new Maven-based Google App Engine Standard Project, 
  the flow is much the same. However, you need to type a Maven group ID and artifact ID:

  [[images/mavenbasedappenginestandard.png]]

  Then you are asked to pick from one of several maven archetypes:

  [[images/selectarchetype.png]]


   The classpath will be setup to build and run with Maven instead of the Eclipse Java builder.

## Run the Project Locally

Cloud Tools for Eclipse uses the standard Eclipse Web Tools Project flow. 
If you're familiar with that, you just need to use the 
"App Engine Standard" server type.

1. Select the project in the Project Explorer or Package Explorer.
2. Open the context menu. (Right click or Ctrl-click)
3. Select Run As > Run on Server

    [[images/runasrunonserver.png]]

4. Select Manually define a new server.
5. For server type, pick Google > App Engine Standard

    [[images/runonserver.png]]

6. Click Finish.
7. Log messages will appear in the console as the server starts up. 
8. Eclipse opens its internal web browser on your application. You can also open 
   an external browser and navigate to [http://localhost:8080](http://localhost:8080). Either way, you'll see a static HTML page with a link to the servlet.

    [[images/helloappengine.png]]

## Debug the Project Locally

Same as above, just select Debug As > Debug on Server instead of Run As > Run on Server. The server stops at any breakpoints you've set, and shows the Eclipse debugger view.

Debugging multi-module projects is not supported. This isn't a common need; but it does mean that if you debug several projects in a row, you need to remove the first project from the server before trying to debug the second. 

## Sign In to Google

You can sign in to a single Google account that is used to deploy your project to App Engine. 

To sign in, either click the little Google G in the lower right hand corner of the Eclipse window or select the File > Sign in to Google... menu item. 

Your system browser (e.g. Firefox) will open outside of Eclipse and ask for the three permissions it needs to manage your App Engine applications:

[[images/requestpermissions.png]]

Click allow and close the window. Eclipse is now signed into your account. 

To logout, either click the little Google G in the lower right hand corner of the Eclipse window or select the File > Sign out of Google... menu item.

For now, if you need to use more than one account, you have to sign out of the first account and then sign into the second. Multi-account support is in development.


## Deploy the Project to App Engine

Prerequisites:

* You need to be signed in as described in the previous section.

* The [appengine-web.xml](https://cloud.google.com/appengine/docs/java/config/appref) file must be in the WEB-INF folder of your web application. 

* The project must have the App Engine Project facet. If you created it using the wizard, it should already have this facet. Otherwise,

  * Right click on the project

  * Select **Properties**

  * Click on **Project Facets**

  * Check the **Google App Engine Standard Java** checkbox if it's not already checked and press the OK button.

To deploy the project to App Engine Standard:

* Right click/Ctrl-click on the project to open the context menu
* Select **Deploy to App Engine Standard**
* A dialog pops up asking you for the Project ID and other deployment parameters. Enter the ID you received from the cloud console and press OK.

[[images/deploydialog.png]]

A background job launches that deploys the project to App Engine. The output of the job is visible in the Console View.

By default, the previous version is stopped and your new code is immediately promoted to receive all traffic for the App Engine project.  If you'd rather manually promote it later using gcloud or the Cloud Console, uncheck "Promote the deployed version to receive all traffic". If you don't want to stop the previous version, uncheck "Stop previous version".

You can specify a specific version for your newly deployed application, if you check "Override generated version".


