### Bind Ionic to your MobileFirst Project and Create your first project
  * In Ecplise, delete all the files in the apps -> MobileFirstDemoApp -> common package
  * Find the blank Ionic folder you created in the last steps.
  * In the www folder, copy over all of the folders and files into the common package
  * In the apps -> MobileFirstDemoApp -> common -> js package, create a wlInit.js file
    * Copy paste code into file
  * Open the index.html
    * Delete ```ng-app=”starter”``` from the body tag
    * Delete the lines related to Cordova
    * Add ```<script src="js/wlInit.js"></script> <script src="js/home/home-module.js"></script> <script src="js/home/home controller.js"></script>``` inside the header.
  * Create a routes.js file
    * Copy and paste code into file
  * Create a home folder in apps -> MobileFirstDemoApp -> common -> js package
    * Create a home-controller.js and home-module.js file
      * Copy and paste more code (Yay! You’re learning!)
  * Create a views folder in apps -> MobileFirstDemoApp -> common
    * Create a home folder
      * Create a home.html file
        * Copy and paste
  * Modify the app.js file
    * Copy and paste
  * Modify the style.css file
    * Add html, body { height: 100%; }
