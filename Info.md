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
Then create the ViewHandler after the page has been loaded. createView() takes configuration-object as input. It has two mandatory parameters.
containerId: the id of the div created above.
configName: the name of a configuration used for this grid.
```javascript
document.addEventListener('DOMContentLoaded', function () {
  createView({ containerId: 'viewhandler', configName: 'Example.config' });
});
```


## Local data




## Datasource




## Domino backend

ViewHandler contains a javascript interface-file called domino.js that's used to simplify data retrieval from a Domino database. To use it the file has to be included.

```javascript
<script src="../../../Scripts/Interface/domino.js"></script>
```












