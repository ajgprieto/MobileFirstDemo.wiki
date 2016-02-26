* ### Download and configure eclipse
  * https://eclipse.org/downloads
  * Download eclipse IDE for Java EE Developers
  * Extract zip to any location
  * Open eclipse.ini in notepad++ or sublime
    * modify the ```-Xms``` field to be ```-Xms1024m```
    * modify the ```-Xmx``` field to be ```-Xmx2048m```
    * add -XVerify:none (if eclipse doesn't open, remove this line)
  * Run Eclipse.exe and on first run, select a location for your workspace (If you already have a workspace, you may want to create a new one specifically for MobileFirst projects).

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
    * Choose any environment you wish to develop for (iPad for us)

* ### Run your MobileFirstProject
  * In Eclipse, expand your project in Project Explorer.
  * In the apps folder, right click the folder with your project name (MobileFirstDemoApp)
    * Run As -> Run on Mobile First Development Server
  * On the top level, right click the project (MobileFirstDemoProject)
    * Open Mobile first console

Next Step:
[Install Node JS, Ionic and Angular](https://github.com/ajgprieto/MobileFirstDemo/wiki/Install-Node-JS-and-set-up-Ionic)