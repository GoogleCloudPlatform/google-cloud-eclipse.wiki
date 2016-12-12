What follows are the steps we go through for release qualification. Generally these will be performed after the plugin has been signed and uploaded to the version specific bucket in GCS; but before the Lorry entry has been approved. 

If no problems are encountered when following these steps, approve the Lorry entry.

If regressions are encountered, file and fix the relevant bugs. Then cut a new release with a new version.  If you discover existing unknown issues (not regressions) these are usually not release blockers, but that needs to be evaluated on a case-by-case basis.

Particular problems to look for are noted below. However, this is far from an exhaustive list. If you find anything suspicious, file a bug and alert the team. Feel free to look for additional problems not covered here, especially around any features that may have been added since the last release. 

1. Open a clean instance of Eclipse 4.5 or 4.6. This should not be the same instance you use for day-to-day development. 

2. Switch to a new empty workspace (**File > Switch Workspace > Other...**). 

3. Install the plugin from the public versioned API such as "https://storage.googleapis.com/cloud-tools-for-eclipse/_version_/". If the plugin has previously been installed in this instance of Eclipse, you should be asked to update. 

4. **Verify** If a warning about unsigned content pops up, make sure none of the jars it's warning about are our first party jars. For example, it's OK if Eclipse warns you that com.google.guava is unsigned. However it's not OK if Eclipse warns you that com.google.cloud.tools.eclipse.util or com.google.cloud.tools.appengine is unsigned.

5. Restart Eclipse.

6. **Verify** You should see a small rainbow colored G in the lower right hand side of the Eclipse window. If not, the plugin may not be installed properly.

7. Click the G.

8. A pop-up should appear in the center of the screen. If any accounts are listed, click the "Sign Out..." button.

9. Click the G again. Your web browser should open showing a list of accounts. Login with whichever one you want to test deployment later. Follow the flow and you should see "Received verification code. You may now close this window...". Close the window.

10. Back in Eclipse, use the wizard to create a new Google App Engine Standard Java project. 

11. In HelloAppEngine.java change 

    `response.getWriter().print("Hello App Engine!\r\n");`

    to 

    `response.getWriter().print("Hello _Today's date_!\r\n");`

    and save the file. 

12. Right click and select **Run As > Run on Server** from the context menu.

13. Click through the next two screens.

14. A web browser (possibly internal to Eclipse) should open up and show you the Hello World HTML page. Click the link to "The servlet".

15. **Verify** that you see "Hello _Today's date_!"