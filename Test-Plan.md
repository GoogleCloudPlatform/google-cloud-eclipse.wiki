What follows are the steps we follow to qualify a build for release. Generally these will be performed after the plugin has been signed and uploaded to the version specific bucket in GCS; but before the Lorry entry has been approved. 

Ideally, these steps should be performed by a different person than the one who cut the release, but that is not required.

If no problems are encountered when following these steps, approve the Lorry entry. (If you also cut the release, you have to ask a different team member to approve the Lorry entry.)

If regressions are encountered, file and fix the relevant bugs. Then cut a new release with a new version.  If you discover existing unknown issues (not regressions) these are usually not release blockers, but that needs to be evaluated on a case-by-case basis.

Particular problems to look for are noted below. However, this is far from an exhaustive list. If you find anything suspicious, file a bug and alert the team. Feel free to look for additional problems not covered here, especially around any features that have been added or refactored since the last release. 

## Prerequisites

1. Create a GCP project in the Cloud Console. Note the account you signed in with and the project ID. You'll need both of these later. *TBD: check with IntelliJ team to see if they have a standard sample project we can use for testing. If not, figure out if we can create one.*

2. If necessary, create an App Engine App in this project. [This link](https://console.cloud.google.com/projectselector/appengine/create?lang=flex_java&st=true) takes you to the application creation flow. *TBD: link to instructions*

## Install

1. Open a clean instance of Eclipse; it's recommended to download a new version from download.eclipse.org. This should not be the same instance you use for day-to-day development. 

2. Switch to a new empty workspace (**File > Switch Workspace > Other...**), unless you have started with a new, empty workspace in step 1.

3. Install the plugin from the public versioned API such as "htt<span></span>ps://storage.googleapis.com/cloud-tools-for-eclipse/*version*/". 

4. **Verify** If a warning about unsigned content pops up, make sure none of the jars it's warning about are our first party jars. For example, it's OK if Eclipse warns you that com.google.guava is unsigned. However it's not OK if Eclipse warns you that com.google.cloud.tools.eclipse.util or com.google.cloud.tools.appengine is unsigned.

   Note: this error is a problem with the build process, not the code. Thus it does not require you to file a bug. However it must be fixed before the release can proceed. 

5. Restart Eclipse.

## Branding

1. The _Eclipse Welcome_ view should open to the _Overview_ page.  
   1. Click on the _Cloud Tools for Eclipse_ entry in the _Overview_ page.  Verify it takes you to the CT4E _Product Overview_ webpage.
   2. Click on the _Home_ button in the _Welcome_ toolbar and select _Tutorials_.  Ensure _Cloud Tools for Eclipse_ section is shown with examples for _App Engine Standard Environment_, _App Engine Flexible Environment_, and _Cloud Dataflow_.  Verify each entry takes you to the corresponding CT4E _Creating an XXX_ webpage.
   3. Click on the _Home_ button in the _Welcome_ toolbar and select _What's New_.  Click on the _Cloud Tools for Eclipse_ entry.  Verify it takes you to the CT4E _Release Notes_ webpage.
   4. Click on the _Home_ button in the _Welcome_ toolbar and select _Migrate_.  (If there does not exist _Migrate_, click on the _Customize_ toolbar button to [add the _Migrate_ root page](https://github.com/GoogleCloudPlatform/google-cloud-eclipse/issues/3191#issuecomment-403057170).)  Click on the _Migration from the Google Plugin for Eclipse (GPE)_ entry. Verify it takes you to the CT4E _Migrating from the Google Plugin for Eclipse_ webpage.
2. Branding: open the _About_ dialog and ensure the GCP feature is shown (see [#1231](https://github.com/GoogleCloudPlatform/google-cloud-eclipse/pull/1231) for an example).

## Login

1. **Verify** You should see a small rainbow colored G in the lower right hand side of the Eclipse window. If not, the plugin may not be installed properly.

7. Click the G.

8. A pop-up should appear in the center of the screen. If any accounts are listed, click the "Sign Out..." button.

9. Click the G again. Your web browser should open showing a list of accounts. Login with whichever one you want to test deployment later. Follow the flow and you should see "Received verification code. You may now close this window...". Close the window.


## Create a New Project and Run it Locally

10. Back in Eclipse, use the wizard to create a new Google App Engine Standard Java project.

11. On the second screen of the wizard add the App Engine API library. 

12. **Verify** there are no build errors in the project, and no warnings except possibly a couple about serialVersionUID.

13. In HelloAppEngine.java change 

    `response.getWriter().print("Hello App Engine!\r\n");`

    to 

    ```
    LogServiceException ex = new LogServiceException(" _Today's date_");
    response.getWriter().print("Hello App Engine on " + ex.getMessage() + "\r\n");
    ```

    Use the quickfix to import `LogServiceException` and save the file. 

13. Right click the project in the Package Explorer and select **Run As > App Engine** from the context menu.

14. A web browser (possibly internal to Eclipse) should open up and show you the Hello World HTML page. Click the link to "The servlet".

15. **Verify** that you see "Hello _Today's date_!"

16. Open the Servers pane in Eclipse.

17. Select the running server and click the red square (Stop).

18. Reload the servlet in the browser and verify that you can no longer connect to the server.

19. Set a breakpoint in the servlet.

20. Right click the project in the Package Explorer and select **Debug As > App Engine** from the context menu.

21. A web browser (possibly internal to Eclipse) should open up and show you the Hello World HTML page.

22. Click the link to "The servlet".

23. **Verify** that the debug perspective opens and stops at the breakpoint.

24. Single step through to the end of the servlet.

25. **Verify** that you see "Hello _Today's date_!"

26. Open the Servers pane in Eclipse.

27. Select the running server and click the red square (Stop).

## Deploy

Sometimes deployment can fail for reasons that have nothing to do with our code. For example, if you log in with a different account than the one that owns the test GCP project, or you enter an incorrect project ID. If you need to correct these things to complete a deployment, that's fine. However, do not qualify the release until you have successfully deployed a project. 

1. In the Eclipse Package Explorer, select your project and activate the context menu.

17. Select **Deploy to App Engine Standard...**

18.  **Verify** that the account you logged in with earlier is already selected.

19. Select the project ID you previously registered in the Cloud Console from the list.

20. Click Deploy. 

21. **Verify** Watch the output in the Eclipse Console view. Make sure there are no obvious problems. You should see a line like "Deployed service [default] to [ht<span></span>tps://_projectname_.appspot.com]" near the end of the output.

22. **Verify** https://_projectname_.appspot.com should open in a browser, possibly the Eclipse internal browser. Check that you see a link to the servlet. 

23. **Verify** Click the link to the servlet. Make sure you see today's date. (i.e. that you're not just looking at an older version of the app.) On occasion, you may need to Shift-F5 to reload the page and/or wait a few minutes (< 10) for App Engine to start serving the new version of the page.)

## Maven

Go back to [Create a New Project and Run it Locally](#user-content-create-a-new-project-and-run-it-locally) and repeat the steps from that point forward, only this time checking the "Create as Maven project" in the wizard.

## Servlet 2.5

Go back to [Create a New Project and Run it Locally](#user-content-create-a-new-project-and-run-it-locally) and repeat the steps from that point forward, only this time using servlet 2.5.

## App Engine Flexible

1. Back in Eclipse, use the wizard to create a new Google App Engine Flexible Java project.

25. **Verify** there are no build errors in the project, and no warnings except possibly a couple about serialVersionUID. 

26. In HelloAppEngine.java change 

    `response.getWriter().print("Hello App Engine!\r\n");`

    to 

    `response.getWriter().print("Hello _Today's date_!\r\n");`

    and save the file.  

27. In the Eclipse Package Explorer, select your project and activate the context menu.

28. Select **Deploy to App Engine Flexible...**

29.  **Verify** that the account you logged in with earlier is already selected.

30. Select the project ID you previously registered in the Cloud Console from the list.

31. Click Deploy. 

32. **Verify** Watch the output in the Eclipse Console view. Make sure there are no obvious problems. You should see a line like "Deployed service [default] to [ht<span></span>tps://_projectname_.appspot.com]" near the end of the output.

33. **Verify** https://_projectname_.appspot.com should open in a browser, possibly the Eclipse internal browser. Check that you see a link to the servlet. 

34. **Verify** Click the link to the servlet. Make sure you see today's date. (i.e. that you're not just looking at an older version of the app.) On occasion, you may need to Shift-F5 to reload the page and/or wait a few minutes (< 10) for App Engine to start serving the new version of the page.)

35.  **Important** Disable the flex application in the cloud console to avoid continuing billing charges which can add up to a few hundred dollars a month for a hello world app. 

## Dataflow

1. _File_ > _New_ > _Other..._ > _Google Cloud Platform_ > _Google Cloud Dataflow Java Program_

1. Enter `com.example` for _Group ID:_ and some value for _Artifact ID:_. Verify _Finish_ is enabled. 

1. Click _Next >_.

1. Select an _Account:_.

1. Select a valid, Dataflow-enabled project ID. Click on the small down arrow of the staging location field to verify existing buckets have been populated into the combo.

1. Enter or select a valid staging location. Verify the info message "Verified bucket ... is accessible." and _Finish_ is enabled.

1. Click _Finish_.

1. _Run_ > _Run Configurations..._. Select _Dataflow Pipeline_ and click the new icon to create a new run configuration.

1. In the _Main_ tab, select the project you created. Select or enter `com.example.StarterPipeline` in _Main class:_.

1. Click _Run_. Verify the _Console_ window shows `INFO: WORLD` and `INFO: HELLO`.

1. _Run_ > _Run Configurations..._. Select the configuration you created earlier, and select the _Pipeline Arguments_ tab.

1. Select _DataflowRunner_. Wait for a second, and verify _Pipeline Options_ change to list many more options.

1. Uncheck _Use Default Dataflow options_. This should enable all the fields under the checkbox. (FYI, all the fields under the checkbox are supposed to be disabled when the checkbox is ticked, but due to a bug, you might see some of them are enabled beforehand.)

1. Select an account and a project ID.

1. Enter `<a unique, non-existing bucket name to create>/subfolder` in the staging location. You'll see an error message "Cloud not fetch bucket ...". Verify _Create Bucket_ is enabled.

1. Click _Create Bucket_. The dialog should show a message that the bucket is created.

1. Click _Apply_ and then _Run_.

1. Verify the _Console_ window shows logs about staging/uploading files and the Developers Console URL.

1. Cleanup: Delete the bucket you created through the Developers Console after finishing the test plan.

## GCP Status

1. Verify the GCP status widget setting matches that in the GCP menu item.
2. Click on the GCP status menu item to open the status.cloud.google.com page. Verify the status matches.
3. Disconnect from the network and select the GCP status menu item.
   - The status menu item should show a gray sign.
   - There should be a status page load failed error dialog.
   - The status hover / GCP menu item should show Cannot connect to Google Cloud Platform
4. Reconnect and wait approximately 30 seconds and the status widget should reflect the GCP status again.


## Error Log

**Verify**  Open the Error log (not the same thing as the problems view) and verify that no exceptions have been thrown at any point during this process.