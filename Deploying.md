This section will take you through the steps of authenticating with Google and deploying your project to Google App Engine.

# Sign In to Google

You can sign in to a single Google account that is used to deploy your project to App Engine. 

To sign in, either click the little Google G in the lower right hand corner of the Eclipse window or select the File > Sign in to Google... menu item. 

Your system browser (e.g. Firefox, Chrome, Internet Explorer, etc.) will open outside of Eclipse and ask for the three permissions it needs to manage your App Engine applications:

[[images/requestpermissions.png]]

Click Allow and close the window. Eclipse is now signed into your account. 

To logout, either click the little Google G in the lower right hand corner of the Eclipse window or select the File > Manage Google Accounts... menu item.

# Deploy the Project to App Engine

**Prerequisites:**

* The [appengine-web.xml](https://cloud.google.com/appengine/docs/java/config/appref) file must be in the WEB-INF folder of your web application. 

* The project must have the App Engine Project facet. If you created it using the wizard, it should already have this facet. Otherwise,

  * Right click on the project

  * Select **Properties**

  * Click on **Project Facets**

  * Check the **Google App Engine Standard Java** checkbox if it's not already checked and click the OK button.

**To deploy the project to App Engine Standard:**

1. Right click/Ctrl-click on the project to open the context menu
2. Select **Deploy to App Engine Standard**
3. A dialog pops up asking you for the Project ID and other deployment parameters. Enter the ID you received from the cloud console and press OK.

[[images/deploydialog.png]]

A background job launches that deploys the project to App Engine. The output of the job is visible in the Console View.

By default, the previous version is stopped and your new code is immediately promoted to receive all traffic for the App Engine project.  If you'd rather manually promote it later using gcloud or the Cloud Console, uncheck "Promote the deployed version to receive all traffic". If you don't want to stop the previous version, uncheck "Stop previous version".

You can specify a specific version for your newly deployed application, if you check "Override generated version".