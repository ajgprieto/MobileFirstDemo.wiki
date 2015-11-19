### Bind Ionic to your MobileFirst Project and Create your first project
  * In Ecplise, delete all the files in the ```apps/MobileFirstDemoApp/common package```
  * Find the blank Ionic folder you created in the last steps.
  * In the ```www``` folder, copy over all of the folders and files into the common package
  * In the ```apps/MobileFirstDemoApp/common/js``` package, create a ```wlInit.js``` file
    * Copy paste code into file
      * <a href="https://raw.githubusercontent.com/ajgprieto/MobileFirstDemo/master/MobileFirstDemo/apps/MobileFirstDemo/common/js/wlInit.js">wlInit.js</a>
  * Open the index.html
    * Remove ```ng-app="starter"``` from the body tag
    * Delete the following lines related to Cordova  
    ```html
    <!-- cordova script script (this will be a 404 during development) -->
    <script src="cordova.js"></script>
    ```
    * Add the following code to inside the header
    ```html
    <script src="js/wlInit.js"></script>
    <script src="js/home/home-module.js"></script>
    <script src="js/home/home controller.js"></script>
    ```
  * Create a ```routes.js``` file
    * Copy and paste code into file
      * <a href="https://raw.githubusercontent.com/ajgprieto/MobileFirstDemo/master/MobileFirstDemo/apps/MobileFirstDemo/common/js/routes.js">routes.js</a>
  * Create a home folder in ```apps/MobileFirstDemoApp/common/js package```
    * Create a ```home-controller.js``` and ```home-module.js``` file
      * Copy and paste the contents from the following files (Yay! You’re learning!)
        * <a href="https://raw.githubusercontent.com/ajgprieto/MobileFirstDemo/master/MobileFirstDemo/apps/MobileFirstDemo/common/js/home/home-module.js">home-module.js</a>
        * <a href="https://raw.githubusercontent.com/ajgprieto/MobileFirstDemo/master/MobileFirstDemo/apps/MobileFirstDemo/common/js/home/home-controller.js">home-controller.js</a>
  * Create a views folder in ```apps/MobileFirstDemoApp/common```
    * Create a home folder
      * Create a home.html file
        * Copy and paste
          * <a href="https://raw.githubusercontent.com/ajgprieto/MobileFirstDemo/master/MobileFirstDemo/apps/MobileFirstDemo/common/views/home/home.html">home.html</a>
  * Modify the app.js file
    * Copy and paste
      * [app.js](https://github.com/ajgprieto/MobileFirstDemo/blob/master/MobileFirstDemo/apps/MobileFirstDemo/common/js/app.js)
  * Modify the style.css file
    * Add 
    ```css    
    html, body { 
         height: 100%;
    }
    ```