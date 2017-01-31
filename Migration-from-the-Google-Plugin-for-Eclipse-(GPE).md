The Google Plugin for Eclipse will not be supported past Eclipse 4.6 Neon. Developers should uninstall it and replace its functionality as follows:

* For App Engine, [install Cloud Tools for Eclipse](https://cloud.google.com/eclipse/docs/quickstart) instead. This uninstalls GPE at the same time. 
* For GWT, install the [GWT Eclipse plugin](https://github.com/gwt-plugins/gwt-eclipse-plugin).
* For Android, migrate your projects to [Android Studio](https://developer.android.com/studio/intro/migrate.html) and use the [Cloud Tools for Android Studio](https://cloud.google.com/android-studio/).

No changes to your code are required, but you will likely need to do some manual configuration of paths in Eclipse. (We are working on making this more automatic.)

Once you have installed Cloud Tools for Eclipse:

1. Open the workspace that contains the old GPE project or [import it into a new workspace](http://help.eclipse.org/neon/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Ftasks%2Ftasks-importproject.htm).
1. Select the project in the Package Explorer. 
1. From the context menu, select **Configure > Convert to App Engine Project**.
