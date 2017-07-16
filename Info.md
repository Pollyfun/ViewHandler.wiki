## Resources

### Internal dependencies

* [jQuery](https://github.com/jquery/jquery)
* [Bootstrap](https://github.com/twbs/bootstrap)
* [Bootstrap-select](https://github.com/silviomoreto/bootstrap-select)
* [AlaSQL](https://github.com/agershun/alasql)
* [es5-shim](https://github.com/es-shims/es5-shim)

### External dependencies
* [jQuery](https://github.com/jquery/jquery)


## Hello world
First include one of the interface files on the page.
```javascript
<script src="../../../Scripts/Interface/local.js"></script>
```
Then create a div with a unique id (here "viewhandler" is used).
```javascript
<div id="viewhandler"></div>
```
Then create the ViewHandler after the page has been loaded. createView() takes a configuration-object as input. It has two mandatory parameters.
* containerId: the id of the div created above.
* configName: the name of the configuration used for this grid.
```javascript
document.addEventListener('DOMContentLoaded', function () {
  createView({ containerId: 'viewhandler', configName: 'Example.config' });
});
```
In a separate javascript-file that's included on the page (it can for example be called viewHandlerConfig.js),
a callback function is triggered. Inside it all grid configurations are placed. In this case there's just one configuration called 'Example.config'.
```javascript
function configureView(viewConfig) {
   var configName = viewConfig.configName;

   if (configName === 'Example.config') {

      var data = [
         {
            "name": "Charity",
            "country": "United States",
            "duration": 143,
            "formating": "red",
            "startdate": "July"
         },
         {
            "name": "Quincy",
            "country": "United States",
            "duration": 176,
            "formating": "yellow",
            "startdate": "April"
         },
         {
            "name": "Ishmael",
            "country": "United States",
            "duration": 123,
            "formating": "green",
            "startdate": "January"
         },
         {
            "name": "Alma",
            "country": "Canada",
            "duration": 67,
            "formating": "red",
            "startdate": "September"
         },
         {
            "name": "Arsenio",
            "country": "United States",
            "duration": 86,
            "formating": "yellow",
            "startdate": "October"
         }];

      viewConfig.addData(data);
   }
}
```
This will create a simple grid with 5 columns and 5 rows.


## Local data




## Datasource




## Domino backend

ViewHandler contains a javascript interface-file called domino.js that's used to simplify data retrieval from a Domino database. To use it the file has to be included.

```javascript
<script src="../../../Scripts/Interface/domino.js"></script>
```












