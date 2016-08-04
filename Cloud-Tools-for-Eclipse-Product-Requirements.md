**Warning: This project is in the early stages of development. What's described here is where we're going, not where we are today.**

Cloud Tools for Eclipse (CT4E) is a plugin that supports development of Java servlet applications on the Google Cloud Platform (GCP) inside the Eclipse Integrated Development Environment (IDE) version 4.5 and later. It enables you to build web applications and sites that run on top of:

* App Engine Standard
* App Engine Flex
* Google Compute Engine (GCE)
* Google Container Environment (GKE)

Cloud Tools for Eclipse depends on the [Eclipse Web Tools Platform (WTP)](http://www.eclipse.org/webtools/). For the many parts of web app development that do not differ from one servlet container to the next, e.g. unit testing and code completion, you develop using standard WTP tools. CT4E provides additional functionality that's useful specifically for applications hosted on the Google Cloud Platform. 

Features include:

* New application wizards
* Load existing projects 
* Run your web application on your local workstation for manual testing
* Debug your web application on your local workstation using the familiar Eclipse debugger
* Code validations for problems specific to the App Engine standard environment
* Deploy web applications to the four environments


## New application wizards

Create sample applications for all four environments in a few clicks.

1. File > New > Project...

2. Expand the Google Cloud Platform folder icon.

3. Select one of the options. Currently "App Engine Standard Java Project" and "Maven Based App Engine Standard Java Project" are available. 
*TBD*: App Engine Flex, Google Compute Engine, and Google Container Engine.

4. Press the Next button.

5. Fill out the form to supply a Project Name and package. (The remaining defaults are fine for initial local development until you're ready to deploy to the cloud.)

CT4E will create a new Eclipse project, complete with WEB-INF folder, appengine-web.xml file, servlet web.xml file, Java classes, HTML documents, and other minimal boilerplate for a simple Hello World application. A pom.xml is included with the Maven project. 

*TBD*: [Java and HTML code is missing in the Maven project](https://github.com/GoogleCloudPlatform/gcloud-eclipse-tools/issues/198).

## Load existing projects 

If [M2Eclipse](http://www.eclipse.org/m2e/) is installed in Eclipse, then an existing Maven based project can be imported into Eclipse. 

1. File > Import

1. Maven > Existing Projects and click "Next" button.

1. Browse to the directory that contains the pom.xml for your project and click "Open".

1. Click Finish.


*TBD: Gradle support*

Other projects can be configured manually. (*TBD: how?*)

## Run your web application on your local workstation for manual testing

When you're ready to try out your new application, select the project in the Eclipse Package Explorer or Project Explorer. From the context menu, select **Run As > Run on Server**. 

Eclipse launches a local server on your workstation that hosts your application. Visit http://localhost:8080/ in any web browser to work with it. 

Log messages from the server will appear in the Eclipse console.

*TBD* There are two runtimes available — App Engine Standard (Generic Server Framework) and App Engine Standard (Custom). You have to choose which one to run on. We plan to reduce this to one.

To run your application using the App Engine Standard runtime, once you select **Run As > Run on Server** the **Run on Server** wizard opens. There you can create a new App Engine Standard runtime or use an existing one. *(This does not work yet)*
* To create a new App Engine Standard runtime, you select the **Manually define a new server** radio button and in the **Select the server type:** list, select the **App Engine Standard** option and click **Next**. Now you can define your new server by selecting the Cloud SDK directory and then click **Finish**.
* To run your application on an existing App Engine Standard runtime, you select the **Choose an existing server** option in the **Run on Server** wizard and select an instance of the App Engine Standard server you would like to use and click **Next**. Then you can move the resources to the server and click **Finish**. 

*TBD* You need to do a lot of manual configuration is a dialog that pops up. We should be able to autoconfigure all of this and not bother the user.

Or, in a maven based project,

1. Run As > Run Configurations
2. Maven Build > DevAppServer
3. Click the Run button
4. Load http://localhost:8080 in browser.

## Debug your web application on your local workstation using the familiar Eclipse debugger


You can set breakpoints in your Java code as with any other Java application.

If instead of **Run As > Run on Server** you select **Debug As > Debug on Server**, then Eclipse will halt execution of the application and open the debugger when the breakpoint is reached.

*TBD* [not yet working with maven](https://github.com/GoogleCloudPlatform/gcloud-eclipse-tools/issues/225)

## Code validations for problems specific to the App Engine Standard environment

If you reference [a non-whitelisted class](https://cloud.google.com/appengine/docs/java/jrewhitelist) in an application targeted to the App Engine Standard environment, GEP will put a red squiggly line under the reference. (The other environments do not place any limits on which Java classes you may use.)

You can exclude particular classes from this validation (e.g. test classes not actually deployed to the server), either individually or as a group. 

## Deploy web application

To deploy the application to the Google Cloud Platform:

1. If you have not already done so, enable the environment you wish to deploy to in the [Google Developer Console](https://console.cloud.google.com/). (For instance, deploying to GCE requires turning on billing.)

2. Get a project ID (formerly known as an application ID) from the Developer console.

3. Add the project ID to your Eclipse project in the GCP settings dialog. (Project > Properties > Google > GCP > *environment* or  Google > GCP settings in the project context menu)

4. Sign in to Google from inside Eclipse by clicking the Sign In to Google button. This opens a web browser where you can enter your login credentials.

5. Select *Run > Deploy* or from the context menu *Deploy*

### Deploy to App Engine Standard

1. Get the project ID from the Developer Console.

1. Set the project ID in the project by either:

  + Setting the value in the *&lt;application&gt;* element in WEB-INF/appengine-web.xml

  + Setting the value in Project > Properties > Google > App Engine > Project ID field

  + If both are set, then the value in the Project ID field wins.

1. Sign in to Google from Eclipse by clicking the Google Login button.

1. From the project's context menu, select *Deploy to App Engine Standard*.

### Configuring the App Engine Standard deployment

1. If you want to change the deployment settings, you can do it by either:

  1. Select Project > Properties > Google > App Engine

  1. Select the *Configure Deploy to App Engine Standard...* menu item from the project's context menu

1. The Project > Properties > Google > App Engine settings is available/enabled only if the project has the App Engine Facet.

1. The App Engine settings tab configures:

  1. Project ID - identifies the App Engine project to use as deploy target for the current project. Overrides the value set in appengine-web.xml.

  1. Version - sets a fix version to use for deployment, enabled only if the "Use auto-versioning" radio button is set to use the value set in the Version field. Can contain lowercase letters, digits, and hyphens. It cannot begin with the prefix "ah-" and the names "default" and "latest" are reserved and cannot be used. Should begin with a letter.

  1. Use auto-versioning - radio button group to enable *timestamp based versioning*, *use appengine-web.xml* or *use the value set in the Version field*. Defaults to use appengine-web.xml.

  1. Service - name of the service to use for deployment, defaults to empty string. If empty, the hint should should say "Service name 'default' will be used".  Can contain numbers, letters, and hyphens. It cannot be longer than 63 characters and cannot start or end with a hyphen. Overrides the value set in appengine-web.xml. 

  1. Always promote - checkbox to enable the promotion of the deployed version to primary, defaults to unchecked.

  1. Bucket - a GCS bucket to use for deployment instead of the default one. Defaults to empty string.

  1. Stop previous version - checkbox to enable stopping the previously running version, defaults to checked.