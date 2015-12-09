### Project Structure
  * Javascript files (in the ```js``` package) call the adapters (in the ```adapters``` package).  
  * The javascript files pass data to the adapter which calls the Java services (in the ```server/java``` package).  
  * The server then calls our web services (stored as jars in the ```server/lib``` package).
  * The web services return Java objects to the server which converts those into JSON strings.
  * The adapter turns these into JSON objects, which can be sent to and read by the javascript files (see, full circle!).

### Create an HTTP adapter
  * Right click the adapters package and select new -> MobileFirst Adapter.
  * In the popup, 
    * under Adapter type: select HTTP Adapter
    * Name your adapter something cool (like ```CoolBeansAdapter``` or something)
    * Check the box for Create procedures for offline JSONStore
      * Name your methods something cool like (```getCucumber```)
    * This should create two files (one ```CoolBeansAdapter-impl.js``` and one ```CoolBeansAdapter.xml```)
  * In the .js file, change each path to the correct path for the webservice you are calling (so if your path is ```services.groupkt.com/country/get/all```, your path is everything after .com).
  * In the .xml file, change the domain to be everything up to the extension (so in this example ```services.groupkt.com```).
  * Now you can test by right clicking your service and selecting Run As -> deploy MobileFirst Adapter.
  * Once the deploy has finished (which your console will tell you when that has happened) you right click the adapter again and select Run As -> Call MobileFirst Adapter

### Calling Adapters (with Angular)
  * Create a js file (```apps/demo/common/js```)
  * Create a function (IE: ```$scope.getUserName = function()```)
  * Inside this function, you have access to any field that is declared as ng-model in the html file by calling ```$scope.<variable name>```
    * (IE: ```<input type="number" ng-model="number">```)
  * You can output to any field inside ```{{<variable name>}}``` in your html file
    * (IE: ```<div class=”errorMsg”>{{errorMsg}}</div>```)
  * Calling the adapter happens inside the js function by writing: 
    
    ```js
    var invocationData = {
      adapter : '<adapter name>', 
      procedure : '<adapter function name>', 
      parameters : [<list of comma separated parameters>]
    }
    ```

    ```js
    WL.Client.invokeProcedure(invocationData, {
      onSuccess : function() {<Your success code here>}, 
      onFailure : function() {<Your failure code here>}
    });
    ```
      * On success and on failure are always needed when calling an adapter
