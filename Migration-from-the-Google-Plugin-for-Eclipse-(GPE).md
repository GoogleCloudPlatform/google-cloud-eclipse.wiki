The Google Plugin for Eclipse will not be supported past Eclipse 4.6 Neon. Developers should uninstall it and replace its functionality as follows:

* For App Engine, [install Cloud Tools for Eclipse](https://cloud.google.com/eclipse/docs/quickstart) instead. This uninstalls GPE at the same time. 
* For GWT, install the [GWT Eclipse plugin](https://github.com/gwt-plugins/gwt-eclipse-plugin).

No changes to your code are required, but you will likely need to do some manual configuration of paths in Eclipse. (We are working on making this more automatic.)

Once you have installed Cloud Tools for Eclipse:

1. Open the workspace that contains the old GPE project or [import it into a new workspace](http://help.eclipse.org/neon/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Ftasks%2Ftasks-importproject.htm).
1. Select the project in the Package Explorer. 
1. From the bottom of the context menu, select **Properties**.
1. In the Properties dialog, select "Project Facets". 
1. Select the checkbox next to these three facets:
      * App Engine Standard Java 1
      * Java 1.7
      * Dynamic Web Module 2.5

   You may need to change the version to match the versions give above. 
   Some projects may have other facets selected too. As long as they don't conflict with these three facets,
   leave them alone.
1. Click **Further configuration available...**
1. Fill the location of your web root folder relative to the project.
1. Click **OK**. The top dialog closes.
1. Click **OK**. The next dialog closes and you see a progress bar while the project updates.
1. Select the project in the Package Explorer. 
1. From the bottom of the context menu, select **Properties**.
1. In the Properties dialog, select "Targeted Runtimes". 
1. Click **New**.
1. In the dialog that opens select **Google > App Engine Standard Runtime**.
1. Click Finish.
1. Verify the Runtime you just created is selected. 
1. Click **OK** to close the dialog. 
1. Select the project in the Package Explorer. 
1. From the bottom of the context menu, select **Properties**.
1. In the Properties dialog, select "Deployment Assembly".
1. Add any directories from the existing project you want uploaded to the server and map them to the relevant deploy paths. For example, a war directory created by the GPE new app wizard should be mapped to /.

*TBD: GPE WTP projects*