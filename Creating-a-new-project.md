
> **Warning**: The word *project* is overloaded in what follows. Two kinds of 
> projects are discussed here: 
> * An *Eclipse Project*, including an Eclipse App Engine Project, comprises 
>   the code on your local development workstation. It has facets and is created inside Eclipse.
> * An *App Engine Project* is the deployed server-side project running on the Google Cloud Platform. It is created in the Google Cloud Console, and supplies a project ID.

There are two flows for creating a new project: Maven-based, and native. The latter flow generates a native Eclipse project, with a simple servlet, which is only buildable and runnable inside the IDE itself. The Maven-based flow generates a new App Engine Standard project, with a simple servlet, based on the [appengine-maven-plugin](https://github.com/GoogleCloudPlatform/app-maven-plugin).

#Create a new Eclipse App Engine Project

1. File > New > Project...

    [[images/newproject.png]]

2. In the filter box type "goo".
3. You should see two wizards, "Google App Engine Standard Java Project" and "Maven-based Google App Engine Standard Java Project". 

    [[images/selectawizard.png]]

##Native Eclipse Project

1. To create a non-Maven-based App Engine project, select the "Google App Engine Standard Java Project" wizard.
2. Type a name for the project and (optionally) a Java package:

    [[images/nativeappenginestandardwizard.png]]

  * You can optionally select libraries ([App Engine API](https://cloud.google.com/appengine/docs/java/apis), [Google Cloud Endpoints](https://cloud.google.com/endpoints/docs/frameworks/java/), and [Objectify](https://github.com/objectify/objectify/wiki)) to add to the build path of the project.

3. Click Finish. 

A project is created inside Eclipse which can be edited in the usual way. For example, 
try editing HelloAppEngine.java inside src/main/java so that it generates HTML instead of plain text. 

##Maven-based Eclipse Project

1. To create a Maven-based App Engine project, select the "Maven-based Google App Engine Standard Java Project" wizard.
2. Enter a [Maven group ID and artifact ID](https://maven.apache.org/guides/mini/guide-naming-conventions.html):

  [[images/mavenbasedappenginestandard.png]]

  * You can optionally select libraries ([App Engine API](https://cloud.google.com/appengine/docs/java/apis), [App Engine Endpoints](https://cloud.google.com/endpoints/docs/frameworks/java/), and [Objectify](https://github.com/objectify/objectify/wiki)) to add to the build dependencies (pom.xml) of the project.

3. Choose a Maven Archetype.

  [[images/selectarchetype.png]]

The classpath will be setup to build and run with Maven instead of the Eclipse Java builder. The project will also be buildable and runnable from the command line.