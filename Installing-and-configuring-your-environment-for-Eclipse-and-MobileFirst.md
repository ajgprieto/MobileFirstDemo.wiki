* ### Download and configure eclipse
  * https://eclipse.org/downloads
  * Download eclipse IDE for Java EE Developers
  * Extract zip to any location
  * Run Eclipse.exe and on first run, select a location for your workspace (If you already have a workspace, you may want to create a new one specifically for MobileFirst projects).

* ### //TODO: Possibly add info for changing the ini file of eclipse

* ### Install Mobile First into Eclipse Workspace
  * [https://marketplace.eclipse.org/content/ibm-mobilefirst-platform-studio](https://marketplace.eclipse.org/content/ibm-mobilefirst-platform-studio) 
    * drag and drop install button from webpage into empty window
  * deselect IBM DOJO and JQuery plugins
  * Click confirm
  * Accept the license agreement (after reading all of it of course. Because everyone reads the license agreements).
  * Wait…(Possibly nap while waiting)

* ### Create new project
  * Right click in project explorer -> new MobileFirst Project
    * name your project (MobileFirstDemoProject for this example)
    * under project templates, select hybrid application
    * name your application name (MobileFirstDemoApp)
  * Right click on project name in project explorer -> new -> MobileFirst Environment
  * Application/Component: 
    * Choose project name
    * Choose any environment you wish to develop in (IPad for us)

* ### Add GSON jar for converting to JSON objects
  * [http://search.maven.org/#artifactdetails%7Ccom.google.code.gson%7Cgson%7C2.4%7Cjar](http://search.maven.org/#artifactdetails%7Ccom.google.code.gson%7Cgson%7C2.4%7Cjar)
  * Click gson-2.4.jar
  * After it finished downloading, drag the jar file into the server -> lib folder for later use

* ### Run your MobileFirstProject
  * Expand your project in Project Explorer
  * In the apps folder, right click the file with your project name (MobileFirstDemoApp)
    * Run As -> Run on Mobile First Development Server
  * On the top level, right click the project (MobileFirstDemoProject)
    * Open Mobile first console
