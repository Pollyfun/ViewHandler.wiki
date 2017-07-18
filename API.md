UNDER CONSTRUCTION !! 👍 

> [Wiki](Home) ▸ [[API Reference]] ▸ **ViewHandler**

# Table of Contents

* <a href="#wiki-header-constructor">**Constructor**</a>
  * <a href="#wiki-constructor">new ViewHandler</a>
* <a href="#wiki-header-core">**ViewHandler**</a>
  * <a href="#wiki-createView">createView</a>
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

* <a href="#wiki-header-column-config">**Column config**</a>
  * <a href="#wiki-column-title">title</a>
  * <a href="#wiki-column-type">type</a>
  * <a href="#wiki-column-width">width</a>
  * <a href="#wiki-column-totals">totals</a>
  * <a href="#wiki-column-sort">sort</a>
  * <a href="#wiki-column-numSort">numSort</a>
  * <a href="#wiki-column-sortDescending">sortDescending</a>
  * <a href="#wiki-column-altSort">altSort</a>
  * <a href="#wiki-column-altFilter">altFilter</a>
  * <a href="#wiki-column-search">search</a>
  * <a href="#wiki-column-lngkey">lngkey</a>
  * <a href="#wiki-column-flag1">flag1</a>
  * <a href="#wiki-column-flag2">flag2</a>
  * <a href="#wiki-column-tag">tag</a>
  * <a href="#wiki-column-link">link</a>
  * <a href="#wiki-column-itemName">itemName</a>





# <a name="header-constructor" href="API#wiki-header-constructor">#</a> Constructor

<a name="constructor" href="API#wiki-constructor">#</a> var grid = new ViewHandler(<i>container, data, columns, options</i>);

>`container` - Container node to create the grid in. This can be a DOM Element, a jQuery node, or a jQuery selector.
>
>`data` - Databinding source. This can either be a regular JavaScript array or a custom object exposing getItem(index) and getLength() functions.
>
>`columns` - An array of column definition objects. See [[Column Options]] for a list of options that can be included on each column definition object.
>
>`options` - Additional options. See [[Grid Options]] for a list of options that can be included.

Create an instance of the grid.

Example usage, taken from [the basic ViewHandler example](http://mleibman.github.com/SlickGrid/examples/example1-simple.html):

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

    grid = new ViewHandler("#myGrid", data, columns, options);
```

# <a name="header-core" href="API#wiki-header-core">#</a> ViewHandler

<a name="createView" href="API#wiki-createView">#</a> ViewHandler.<b>createView</b>(<i>containerId, configName, viewHandlerPath, callback</i>)

--- fill in info ---

<a name="getContainerId" href="API#wiki-getContainerId">#</a> ViewHandler.<b>getContainerId</b>(<i>containerId</i>)

--- fill in info ---

<a name="getWindow" href="API#wiki-getWindow">#</a> ViewHandler.<b>getWindow</b>(<i>containerId</i>)

--- fill in info ---

<a name="getIframeDocument" href="API#wiki-getIframeDocument">#</a> ViewHandler.<b>getIframeDocument</b>(<i>containerId</i>)

--- fill in info ---

<a name="resetFilter" href="API#wiki-resetFilter">#</a> ViewHandler.<b>resetFilter</b>(<i>containerId</i>)

--- fill in info ---

<a name="resizeIframe" href="API#wiki-resizeIframe">#</a> ViewHandler.<b>resizeIframe</b>(<i>onlyIncrease, viewConfig</i>)

--- fill in info ---

<a name="setIframeHeight" href="API#wiki-setIframeHeight">#</a> ViewHandler.<b>setIframeHeight</b>(<i>height, containerId</i>)

--- fill in info ---

<a name="setIframeWidth" href="API#wiki-setIframeWidth">#</a> ViewHandler.<b>setIframeWidth</b>(<i>width, containerId</i>)

--- fill in info ---

<a name="clickedOnParentForm" href="API#wiki-clickedOnParentForm">#</a> ViewHandler.<b>clickedOnParentForm</b>(<i></i>)

--- fill in info ---

<a name="refreshWindow" href="API#wiki-refreshWindow">#</a> ViewHandler.<b>refreshWindow</b>(<i>unid, containerId</i>)

--- fill in info ---

<a name="getExcelColumnsParam" href="API#wiki-getExcelColumnsParam">#</a> ViewHandler.<b>getExcelColumnsParam</b>(<i>containerId</i>)

--- fill in info ---

<a name="retrieveFilterData" href="API#wiki-retrieveFilterData">#</a> ViewHandler.<b>retrieveFilterData</b>(<i>cfg, containerId</i>)

--- fill in info ---

<a name="getOffsetY" href="API#wiki-getOffsetY">#</a> ViewHandler.<b>getOffsetY</b>(<i>domId</i>)

--- fill in info ---

<a name="createExcel" href="API#wiki-createExcel">#</a> ViewHandler.<b>createExcel</b>(<i>uri, unids</i>)

--- fill in info ---

<a name="doFullSearch" href="API#wiki-doFullSearch">#</a> ViewHandler.<b>doFullSearch</b>(<i>searchCriteria, containerId</i>)

--- fill in info ---

<a name="hasGlobalSearch" href="API#wiki-hasGlobalSearch">#</a> ViewHandler.<b>hasGlobalSearch</b>(<i>containerId</i>)

--- fill in info ---

<a name="printFilters" href="API#wiki-printFilters">#</a> ViewHandler.<b>printFilters</b>(<i>containerId</i>)

--- fill in info ---

<a name="refreshDrop" href="API#wiki-refreshDrop">#</a> ViewHandler.<b>refreshDrop</b>(<i>dropFilter, containerId</i>)

--- fill in info ---

<a name="createGroup" href="API#wiki-createGroup">#</a> ViewHandler.<b>createGroup</b>(<i>groupName, members, rules, containerId</i>)

--- fill in info ---

<a name="getGroupFromCollection" href="API#wiki-getGroupFromCollection">#</a> ViewHandler.<b>getGroupFromCollection</b>(<i>collection, groupName, containerId</i>)

--- fill in info ---

<a name="selectMembersFromGroup" href="API#wiki-selectMembersFromGroup">#</a> ViewHandler.<b>selectMembersFromGroup</b>(<i>dropFilter, group, containerId</i>)

--- fill in info ---

<a name="createDOMOption" href="API#wiki-createDOMOption">#</a> ViewHandler.<b>createDOMOption</b>(<i>value, text, selected, attributes, containerId</i>)

--- fill in info ---

<a name="createActiveFilterDOM" href="API#wiki-createActiveFilterDOM">#</a> ViewHandler.<b>createActiveFilterDOM</b>(<i>activeFilters, containerId</i>)

--- fill in info ---

<a name="query" href="API#wiki-query">#</a> ViewHandler.<b>query</b>(<i>sql, containerId</i>)

--- fill in info ---

<a name="queryParam1" href="API#wiki-queryParam1">#</a> ViewHandler.<b>queryParam1</b>(<i>sql, param1, containerId</i>)

--- fill in info ---

<a name="getColumnInfoQty" href="API#wiki-getColumnInfoQty">#</a> ViewHandler.<b>getColumnInfoQty</b>(<i>containerId</i>)

--- fill in info ---

<a name="getColumnInfoFromTitle" href="API#wiki-getColumnInfoFromTitle">#</a> ViewHandler.<b>getColumnInfoFromTitle</b>(<i>title, containerId</i>)

--- fill in info ---

<a name="getColumnInfoFromIndex" href="API#wiki-getColumnInfoFromIndex">#</a> ViewHandler.<b>getColumnInfoFromIndex</b>(<i>index, containerId</i>)

--- fill in info ---

<a name="getSQLSelect" href="API#wiki-getSQLSelect">#</a> ViewHandler.<b>getSQLSelect</b>(<i>containerId</i>)

--- fill in info ---

<a name="extractCellValue" href="API#wiki-extractCellValue">#</a> ViewHandler.<b>extractCellValue</b>(<i>value, containerId</i>)

--- fill in info ---

<a name="addPostConfigurationCallback" href="API#wiki-addPostConfigurationCallback">#</a> ViewHandler.<b>addPostConfigurationCallback</b>(<i>sharedCallback</i>)

--- fill in info ---

<a name="getSharedCallback" href="API#wiki-getSharedCallback">#</a> ViewHandler.<b>getSharedCallback</b>(<i></i>)

--- fill in info ---

<a name="addDataStoreConfigurator" href="API#wiki-addDataStoreConfigurator">#</a> ViewHandler.<b>addDataStoreConfigurator</b>(<i>dataStoreConfigurator</i>)

--- fill in info ---

<a name="getDataStoreConfigurator" href="API#wiki-getDataStoreConfigurator">#</a> ViewHandler.<b>getDataStoreConfigurator</b>(<i></i>)

--- fill in info ---

<a name="addRetrieveDataFunction" href="API#wiki-addRetrieveDataFunction">#</a> ViewHandler.<b>addRetrieveDataFunction</b>(<i>fcn</i>)

--- fill in info ---

<a name="getRetrieveDataFunction" href="API#wiki-getRetrieveDataFunction">#</a> ViewHandler.<b>getRetrieveDataFunction</b>(<i></i>)

--- fill in info ---

<a name="getDataStoresLooped" href="API#wiki-getDataStoresLooped">#</a> ViewHandler.<b>getDataStoresLooped</b>(<i>dataStoreIndex, searchCriteria, containerId</i>)

--- fill in info ---

<a name="finalizeConfiguration" href="API#wiki-finalizeConfiguration">#</a> ViewHandler.<b>finalizeConfiguration</b>(<i>containerId</i>)

--- fill in info ---

<a name="hasGlobalData" href="API#wiki-hasGlobalData">#</a> ViewHandler.<b>hasGlobalData</b>(<i>dataStoreIndex, containerId</i>)

--- fill in info ---

<a name="createGlobalData" href="API#wiki-createGlobalData">#</a> ViewHandler.<b>createGlobalData</b>(<i>dataStoreIndex, data, containerId</i>)

--- fill in info ---

<a name="appendGlobalData" href="API#wiki-appendGlobalData">#</a> ViewHandler.<b>appendGlobalData</b>(<i>dataStoreIndex, data, containerId</i>)

--- fill in info ---

<a name="refreshProgress" href="API#wiki-refreshProgress">#</a> ViewHandler.<b>refreshProgress</b>(<i>qtyDOMRows, containerId</i>)

--- fill in info ---

<a name="getViewConfig" href="API#wiki-getViewConfig">#</a> ViewHandler.<b>getViewConfig</b>(<i>containerId</i>)

--- fill in info ---

<a name="refreshDOM" href="API#wiki-refreshDOM">#</a> ViewHandler.<b>refreshDOM</b>(<i>containerId</i>)

--- fill in info ---




Called after plugins are registered. Normally, this is called by the constructor, so you don't need to call it. However, in certain cases you may need to delay the initialization until some other process has finished. In that case, set the `explicitInitialization` option to `true` and call the `grid.init()` manually.

<a name="getData" href="API#wiki-getData">#</a> ViewHandler.<b>getData</b>(<i></i>)

Returns an array of every data object, unless you're using `DataView` in which case it returns a DataView object.

<a name="getDataItem" href="API#wiki-getDataItem">#</a> ViewHandler.<b>getDataItem</b>(<i>index</i>)

>`index` - Item index.

Returns the databinding item at a given position.
```javascript
// Get the id of the 15th item
var id15 = grid.getDataItem(14).id;
```

<a name="setData" href="API#wiki-setData">#</a> ViewHandler.<b>setData</b>(<i>newData, scrollToTop</i>)

>`data` - New databinding source. This can either be a regular JavaScript array or a custom object exposing `getItem(index)` and `getLength()` functions.

>`scrollToTop` - If true, the grid will reset the vertical scroll position to the top of the grid. 

Sets a new source for databinding and removes all rendered rows.  Note that this doesn't render the new rows - you can follow it with a call to `render()` to do that.

<a name="getDataLength" href="API#wiki-getDataLength">#</a> ViewHandler.<b>getDataLength</b>(<i></i>)

Returns the size of the databinding source.
```javascript
// Create an array of just the ids from every data item
var ids = [];
for (var i=0; i<grid.getDataLength() ; i++) {
  ids.push(grid.getDataItem(i).id);
}
```
<a name="getOptions" href="API#wiki-getOptions">#</a> grid.<b>getOptions</b>(<i></i>)

Returns an object containing all of the Grid options set on the grid. [See a list of Grid Options here](https://github.com/mleibman/SlickGrid/wiki/Grid-Options).
```javascript
// Find all elements that are currently selected
var $selectedCells = $('.' + grid.getOptions().selectedCellCssClass);
```
<a name="getSelectedRows" href="API#wiki-getSelectedRows">#</a> grid.<b>getSelectedRows</b>(<i></i>)

Returns an array of row indices corresponding to the currently selected rows.

<a name="getSelectionModel" href="API#wiki-getSelectionModel">#</a> grid.<b>getSelectionModel</b>(<i></i>)

Returns the current SelectionModel. [See here for more information about SelectionModels](https://github.com/mleibman/SlickGrid/wiki/Handling-selection).

<a name="setOptions" href="API#wiki-setOptions">#</a> grid.<b>setOptions</b>(<i>options</i>)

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
<a name="setSelectedRows" href="API#wiki-setSelectedRows">#</a> grid.<b>setSelectedRows</b>(<i>rowsArray</i>)

> `rowsArray` - An array of row numbers.


<a name="columnConfig" href="API#wiki-headercolumnConfig">#</a> <b>columnConfig</b>

--- fill in info ---

# <a name="header-column-config" href="API#wiki-header-column-config">#</a> Column config

Example usage, taken from [the basic ViewHandler example](http://mleibman.github.com/SlickGrid/examples/example1-simple.html):

```javascript
  viewConfig.addColumns([
    { title: 'country', type: COLUMN.DROPDOWN_MULTIPLE },
    { title: 'formating', type: COLUMN.DROPDOWN },
    { title: 'duration', numSort: true },
    { title: 'startdate', altSort: true }
  ]);
```

<a name="column-title" href="API#wiki-column-title">#</a> <b>title</b>

A unique string identifier for the column. This is required if the column is going to be configured in any way.
When using a Domino backend, this value must match the column title of the view.

<a name="column-type" href="API#wiki-column-type">#</a> <b>type</b>

Determines how the column is to be used. The following values are supported:
>`COLUMN.LABEL` - A label is shown for the column (this is the default type). 
>
>`COLUMN.HIDDEN` - A hidden column.
>
>`COLUMN.TEXT_SEARCH` - Not yet implemented.
>
>`COLUMN.DROPDOWN` - A dropdown filter with single selection.
>
>`COLUMN.DROPDOWN_MULTIPLE ` - A dropdown filter with multiple selection.
>
>`COLUMN.CLASSES` - A hidden column. The value in the cell is added as classes to the DOM ul-row. Used for css.

<br>[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Basic.LabelHidden/Example.html)

<a name="column-width" href="API#wiki-column-width">#</a> <b>width</b>


The width of the column in pixels. When it's not defined, a default column width of 100px is used.
When using a Domino backend, the width of the columns are automatically extracted from the view and used.
<br>[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Basic.ColumnWidth/Example.html)

<a name="column-totals" href="API#wiki-column-totals">#</a> <b>totals</b>

`true` Creates a totals row at the bottom of the grid. The content of the visible cells of the column are summarized.
<br>[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Advanced.Totals/Example.html)

<a name="column-sort" href="API#wiki-column-sort">#</a> <b>sort</b>

`true` Make this the default sort column.
<br>[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Basic.InitialSort/Example.html)

<a name="column-numSort" href="API#wiki-column-numSort">#</a> <b>numSort</b>

`true` Use numerical sorting.
<br>[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Basic.NumericSort/Example.html)

<a name="column-sortDescending" href="API#wiki-column-sortDescending">#</a> <b>sortDescending</b>

`true` Sort this column descending by default.
<br>[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Basic.DescendingSort/Example.html)

<a name="column-altSort" href="API#wiki-column-altSort">#</a> <b>altSort</b>

`true` Sorting a column on a different value than what's shown. This value must be present in the cell data.
<br>[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Advanced.AltColumnSort/Example.html)

<a name="column-altFilter" href="API#wiki-column-altFilter">#</a> <b>altFilter</b>

`true` For alternative sorting of entries in a dropdown filter.
<br>[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Dropdown.AltSort/Example.html)

<a name="column-search" href="API#wiki-column-search">#</a> <b>search</b>

`true` Can be used when the type is `COLUMN.DROPDOWN`. Creates a input field for text searches at the top of the dropdown filter when it's open.
<br>[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Demo/Example.html)

<a name="column-lngkey" href="API#wiki-column-lngkey">#</a> <b>lngkey</b>

A string value. Can be used for custom localization logic (not built-in).
<br>[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Advanced.Localization/Example.html)

<a name="column-flag1" href="API#wiki-column-flag1">#</a> <b>flag1</b>

Optional setting to be used as desired.

<a name="column-flag2" href="API#wiki-column-flag2">#</a> <b>flag2</b>

Optional setting to be used as desired.

<a name="column-tag" href="API#wiki-column-tag">#</a> <b>tag</b>

Deprecated. Optional setting to be used as desired.

<a name="column-link" href="API#wiki-column-link">#</a> <b>link</b>

Deprecated. `true` Creates a link to the document. Used only for Domino backends.

<a name="column-itemName" href="API#wiki-column-itemName">#</a> <b>itemName</b>

Deprecated.
