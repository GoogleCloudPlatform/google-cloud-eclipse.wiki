## Warning: Forward looking plans here. Not quite true as of today. ##

The Google Plugin for Eclipse will not be supported past Eclipse 4.6 Neon. Developers should uninstall it and replace its functionality as follows:

* For App Engine, [install Cloud Tools for Eclipse](https://cloud.google.com/eclipse/docs/quickstart) instead. This uninstalls GPE at the same time. 
* For GWT, install the [GWT Eclipse plugin](https://github.com/gwt-plugins/gwt-eclipse-plugin).


No changes to your code are required. 

Once you have installed Cloud Tools for Eclipse:

1. Assign the App Engine Standard Java facet to your existing project.
2. *TBD: Is there a GPE facet to remove?*

### Cloud SQL

__TBD: write docs describing how to use standard Eclipse MySQL tooling with Cloud SQL.__

### Client Library Browser

__TBD: write docs describing how to install [Google client libraries](https://developers.google.com/api-client-library/java/) into a project. __