The GCloud Eclipse Plugin (GEP) supports development of Java servlet applications on the Google Cloud Platform (GCP) inside the Eclipse Integrated Development Environment (IDE) version 4.5 and later. It enables you to build web applications and sites that run on top of:

* App Engine Standard
* App Engine Flex
* Google Compute Engine (GCE)
* Google Container Environment (GKE)

## Build environment

All code will be hosted in the open on Github. Design docs, issue trackers, and the like
will also be hosted on Github. 

Build will be based on Maven and tycho.

Eclipse settings will be checked into the repo for easy development and import.

Travis will be used for continuous integration and testing. 

Java 7 or later will be assumed.

File encoding is UTF-8.

The [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)
is followed. 

Official plugin releases will be signed by Google and can be installed from Google's Eclipse download site. 

## Eclipse integration

The plugin will be based on the [Eclipse Web Tools Platform (WTP)](http://www.eclipse.org/webtools/).

There will be a single *feature* and and multiple *plugins*. Note that here "features" and "plugins" are technical terms that have almost the reverse of their normal meanings. A "feature" is a group of bundled functionality installed as a unit. Each feature contains multiple "plugins" that provide specific functionality such as authorization, deployment, problem reports, etc. 

## GCP integration

For most interactions with the Google Cloud Platform, the GEP will shell out to the [`gcloud` tool](https://cloud.google.com/sdk/) rather than invoking network services directly. The details are hidden from the user.

`gcloud` will be bundled along with the GEP. 


## New application wizards

## Load existing projects 

If [M2Eclipse](http://www.eclipse.org/m2e/) is installed in Eclipse, then an existing Maven based project can be imported into 
Eclipse. 

## Run your web application on your local workstation for manual testing


## Debug your web application on your local workstation with the Eclipse debugger


## Code validations for problems specific to the App Engine Standard environment

GEP will reference a white list of Java classes available in the App Engine Standard environment. 

## Authentication and Authorization

The [ide-login](https://github.com/GoogleCloudPlatform/ide-login) library.

GEP launches a web browser that requests these crendetials:


TBD: how are they stored? 

## Deploy web application

### Prerequisites:

In order to deploy, several things must first be done in the DevConsole
outside of Eclipse. In particular,

1. The environment you're deploying to must be enabled in the [Google Developer Console](https://console.cloud.google.com/). 

2. Billing should be turned on. (Required for GCE, GKE, and App Engine Flex).

3. Create a project with  name and ID in the Developer console.


### Deployment Details
