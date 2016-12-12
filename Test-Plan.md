What follows are the steps we go through for release qualification. Generally these will be performed after the plugin has been signed and uploaded to the version specific bucket in GCS; but before the Lorry entry has been approved. 

If no problems are encountered when following these steps, approve the Lorry entry.

If regressions are encountered, file and fix the relevant bugs. Then cut a new release with a new version.  If you discover existing unknown issues (not regressions) these are usually not release blockers, but that needs to be evaluated on a case-by-case basis.

Particular problems to look for are noted below. However, this is far from an exhaustive list. If you find anything suspicious, file a bug and alert the team.

1. Open a clean instance of Eclipse 4.5 or 4.6. This should not be the same instance you use for day-to-day development. 

2. Switch to a new empty workspace (**File > Switch Workspace > Other...**). 

3. Install the plugin from the public versioned API such as "https://storage.googleapis.com/cloud-tools-for-eclipse/_version_/". If the plugin has previously been installed in this instance of Eclipse, you should be asked to update. 

4. *Verify* If a warning about unsigned content pops up, make sure none of the jars it's warning about are our first party jars. For example, it's OK if Eclipse warns you that com.google.guava is unsigned. However it's not OK if Eclipse warns you that com.google.cloud.tools.eclipse.util or com.google.cloud.tools.appengine is unsigned.

5. Restart Eclipse.