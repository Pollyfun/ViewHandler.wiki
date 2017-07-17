> [Wiki](Home) ▸ [[API Reference]] ▸ **ViewHandler**

# Table of Contents

* <a href="#wiki-header-constructor">**Constructor**</a>
  * <a href="#wiki-constructor">new ViewHandler</a>
* <a href="#wiki-header-core">**ViewHandler**</a>
  * <a href="#wiki-getContainerId">getContainerId</a>
  * <a href="#wiki-getWindow">getWindow</a>
  * <a href="#wiki-getIframeDocument">getIframeDocument</a>
  * <a href="#wiki-resetFilter">resetFilter</a>
  * <a href="#wiki-resizeIframe">resizeIframe</a>
  * <a href="#wiki-setIframeHeight">setIframeHeight</a>
  * <a href="#wiki-setIframeWidth">setIframeWidth</a>
  * <a href="#wiki-clickedOnParentForm">clickedOnParentForm</a>
  * <a href="#wiki-refreshWindow">refreshWindow</a>
  * <a href="#wiki-getExcelColumnsParam">getExcelColumnsParam</a>
  * <a href="#wiki-retrieveFilterData">retrieveFilterData</a>
  * <a href="#wiki-getOffsetY">getOffsetY</a>
  * <a href="#wiki-createExcel">createExcel</a>
  * <a href="#wiki-doFullSearch">doFullSearch</a>
  * <a href="#wiki-hasGlobalSearch">hasGlobalSearch</a>
  * <a href="#wiki-printFilters">printFilters</a>
  * <a href="#wiki-refreshDrop">refreshDrop</a>
  * <a href="#wiki-createGroup">createGroup</a>
  * <a href="#wiki-getGroupFromCollection">getGroupFromCollection</a>
  * <a href="#wiki-selectMembersFromGroup">selectMembersFromGroup</a>
  * <a href="#wiki-createDOMOption">createDOMOption</a>
  * <a href="#wiki-createActiveFilterDOM">createActiveFilterDOM</a>
  * <a href="#wiki-query">query</a>
  * <a href="#wiki-queryParam1">queryParam1</a>
  * <a href="#wiki-getColumnInfoQty">getColumnInfoQty</a>
  * <a href="#wiki-getColumnInfoFromTitle">getColumnInfoFromTitle</a>
  * <a href="#wiki-getColumnInfoFromIndex">getColumnInfoFromIndex</a>
  * <a href="#wiki-getSQLSelect">getSQLSelect</a>
  * <a href="#wiki-extractCellValue">extractCellValue</a>
  * <a href="#wiki-createView">createView</a>
  * <a href="#wiki-addPostConfigurationCallback">addPostConfigurationCallback</a>
  * <a href="#wiki-getSharedCallback">getSharedCallback</a>
  * <a href="#wiki-addDataStoreConfigurator">addDataStoreConfigurator</a>
  * <a href="#wiki-getDataStoreConfigurator">getDataStoreConfigurator</a>
  * <a href="#wiki-addRetrieveDataFunction">addRetrieveDataFunction</a>
  * <a href="#wiki-getRetrieveDataFunction">getRetrieveDataFunction</a>
  * <a href="#wiki-getDataStoresLooped">getDataStoresLooped</a>
  * <a href="#wiki-finalizeConfiguration">finalizeConfiguration</a>
  * <a href="#wiki-hasGlobalData">hasGlobalData</a>
  * <a href="#wiki-createGlobalData">createGlobalData</a>
  * <a href="#wiki-appendGlobalData">appendGlobalData</a>
  * <a href="#wiki-refreshProgress">refreshProgress</a>
  * <a href="#wiki-getViewConfig">getViewConfig</a>
  * <a href="#wiki-refreshDOM">refreshDOM</a>

* <a href="#wiki-header-columns">**Columns**</a>
  * <a href="#wiki-autosizeColumns">autosizeColumns</a>
  * <a href="#wiki-getColumnIndex">getColumnIndex</a>

 


# <a name="header-constructor" href="Slick.Grid#wiki-header-constructor">#</a> Constructor

<a name="constructor" href="Slick.Grid#wiki-constructor">#</a> var grid = new Slick.Grid(<i>container, data, columns, options</i>);

>`container` - Container node to create the grid in. This can be a DOM Element, a jQuery node, or a jQuery selector.
>
>`data` - Databinding source. This can either be a regular JavaScript array or a custom object exposing getItem(index) and getLength() functions.
>
>`columns` - An array of column definition objects. See [[Column Options]] for a list of options that can be included on each column definition object.
>
>`options` - Additional options. See [[Grid Options]] for a list of options that can be included.

Create an instance of the grid.

Example usage, taken from [the basic Slickgrid example](http://mleibman.github.com/SlickGrid/examples/example1-simple.html):

```javascript
  var grid;
  var columns = [
    {id: "title", name: "Title", field: "title"},
    {id: "duration", name: "Duration", field: "duration"},
    {id: "%", name: "% Complete", field: "percentComplete"},
    {id: "start", name: "Start", field: "start"},
    {id: "finish", name: "Finish", field: "finish"},
    {id: "effort-driven", name: "Effort Driven", field: "effortDriven"}
  ];

  var options = {
    enableCellNavigation: true,
    enableColumnReorder: false
  };

  $(function () {
    var data = [];
    for (var i = 0; i < 500; i++) {
      data[i] = {
        title: "Task " + i,
        duration: "5 days",
        percentComplete: Math.round(Math.random() * 100),
        start: "01/01/2009",
        finish: "01/05/2009",
        effortDriven: (i % 5 == 0)
      };
    }

    grid = new Slick.Grid("#myGrid", data, columns, options);
```

# <a name="header-core" href="Slick.Grid#wiki-header-core">#</a> ViewHandler

<a name="init" href="Slick.Grid#wiki-init">#</a> ViewHandler.<b>init</b>(<i></i>)

Initializes the grid. 

<a name="init" href="Slick.Grid#wiki-getContainerId">#</a> ViewHandler.<b>getContainerId</b>(<i></i>)

Initializes the grid. 






Called after plugins are registered. Normally, this is called by the constructor, so you don't need to call it. However, in certain cases you may need to delay the initialization until some other process has finished. In that case, set the `explicitInitialization` option to `true` and call the `grid.init()` manually.

<a name="getData" href="Slick.Grid#wiki-getData">#</a> ViewHandler.<b>getData</b>(<i></i>)

Returns an array of every data object, unless you're using `DataView` in which case it returns a DataView object.

<a name="getDataItem" href="Slick.Grid#wiki-getDataItem">#</a> ViewHandler.<b>getDataItem</b>(<i>index</i>)

>`index` - Item index.

Returns the databinding item at a given position.
```javascript
// Get the id of the 15th item
var id15 = grid.getDataItem(14).id;
```

<a name="setData" href="Slick.Grid#wiki-setData">#</a> ViewHandler.<b>setData</b>(<i>newData, scrollToTop</i>)

>`data` - New databinding source. This can either be a regular JavaScript array or a custom object exposing `getItem(index)` and `getLength()` functions.

>`scrollToTop` - If true, the grid will reset the vertical scroll position to the top of the grid. 

Sets a new source for databinding and removes all rendered rows.  Note that this doesn't render the new rows - you can follow it with a call to `render()` to do that.

<a name="getDataLength" href="Slick.Grid#wiki-getDataLength">#</a> ViewHandler.<b>getDataLength</b>(<i></i>)

Returns the size of the databinding source.
```javascript
// Create an array of just the ids from every data item
var ids = [];
for (var i=0; i<grid.getDataLength() ; i++) {
  ids.push(grid.getDataItem(i).id);
}
```
<a name="getOptions" href="Slick.Grid#wiki-getOptions">#</a> grid.<b>getOptions</b>(<i></i>)

Returns an object containing all of the Grid options set on the grid. [See a list of Grid Options here](https://github.com/mleibman/SlickGrid/wiki/Grid-Options).
```javascript
// Find all elements that are currently selected
var $selectedCells = $('.' + grid.getOptions().selectedCellCssClass);
```
<a name="getSelectedRows" href="Slick.Grid#wiki-getSelectedRows">#</a> grid.<b>getSelectedRows</b>(<i></i>)

Returns an array of row indices corresponding to the currently selected rows.

<a name="getSelectionModel" href="Slick.Grid#wiki-getSelectionModel">#</a> grid.<b>getSelectionModel</b>(<i></i>)

Returns the current SelectionModel. [See here for more information about SelectionModels](https://github.com/mleibman/SlickGrid/wiki/Handling-selection).

<a name="setOptions" href="Slick.Grid#wiki-setOptions">#</a> grid.<b>setOptions</b>(<i>options</i>)

> `options` - An object with configuration options.

Extends grid options with a given hash. If there is an active edit, the grid will attempt to commit the changes and only continue if the attempt succeeds.
```javascript
// set a new CSS class for selected cells
grid.setOptions( { selectedCellCssClass: "newSelection" } );

// Select the first row
grid.setSelectedRows([0]);

// get the elements for the selected cells
$('.newSelection');
```
<a name="setSelectedRows" href="Slick.Grid#wiki-setSelectedRows">#</a> grid.<b>setSelectedRows</b>(<i>rowsArray</i>)

> `rowsArray` - An array of row numbers.


