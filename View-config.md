After a ViewHandler object has been created, it calls the configureView() callback function (which you have to create for configuring the grid). A configuration object 'viewConfig' is provided. This is filled in to customize the grid.

```javascript
function configureView(viewConfig) {
   // configure the grid here by setting options and callbacks on the viewConfig object
}
```

* <a href="#wiki-header-functions">**Functions**</a>
  * <a href="#wiki-functions-addDataStore">addDataStore</a>
  * <a href="#wiki-functions-addData">addData</a>
  * <a href="#wiki-functions-addColumns">addColumns</a>
  * <a href="#wiki-functions-addFilter">addFilter</a>
  * <a href="#wiki-functions-addCss">addCss</a>
  * <a href="#wiki-functions-setDbPath">setDbPath</a>
  * <a href="#wiki-functions-getDbPath">getDbPath</a>

* <a href="#wiki-header-callbacks">**Callbacks**</a>
  * <a href="#wiki-callback-convertDisplayValue">convertDisplayValue</a>
  * <a href="#wiki-callback-convertFilterOptionText">convertFilterOptionText</a>
  * <a href="#wiki-callback-handleFilterOptions">handleFilterOptions</a>
  * <a href="#wiki-callback-overrideActiveFilterValue">overrideActiveFilterValue</a>
  * <a href="#wiki-callback-refreshSummary">refreshSummary</a>
  * <a href="#wiki-callback-refreshBackgroundRows">refreshBackgroundRows</a>
  * <a href="#wiki-callback-refreshProgress">refreshProgress</a>
  * <a href="#wiki-callback-preprocessData">preprocessData</a>
  * <a href="#wiki-callback-translateWord">translateWord</a>

* <a href="#wiki-header-settings">**Settings**</a>
  * <a href="#wiki-settings-configName">configName</a>
  * <a href="#wiki-settings-skipSortArrows">skipSortArrows</a>
  * <a href="#wiki-settings-where">where</a>
  * <a href="#wiki-settings-orderBy">orderBy</a>
  * <a href="#wiki-settings-createFullDOM">createFullDOM</a>

# <a name="header-functions" href="View-config#wiki-header-functions">#</a> Functions
<a name="functions-addDataStore" href="View-config#wiki-functions-addDataStore">#</a><b>addDataStore</b>(<i>url, category, alias</i>)<br>
Adding a datasource to be used for the grid.
```javascript
viewConfig.addDataStore('standard-data.json');
```
`url` text.<br>
`category` Optional. Used for Domino backends to set the restricttocategory parameter.<br>
`alias` Optional. The data will be stored in a storage with this name. Useful if more than one storage is used. If not set the alias 'data' is used.<br>
[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Basic.GridFromDatasource/Example.html)

<a name="functions-addData" href="View-config#wiki-functions-addData">#</a><b>addData</b>(<i>data, alias</i>)<br>
Adding data to a storage.
```javascript
var data = [
{
  "name": "Charity",
  "country": "United States",
  "startdate": "July"
},
{
  "name": "Quincy",
  "country": "United States",
  "startdate": "April"
}];
viewConfig.addData(data);
```
`data` data<br>
`alias` Optional. The data will be stored in a storage with this name. Useful if more than one storage is used. If not set the alias 'data' is used.<br>
[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Basic.GridFromData/Example.html)

<a name="functions-addColumns" href="View-config#wiki-functions-addColumns">#</a><b>addColumns</b>(<i>columns</i>)<br>
For customizing the columns. For all settings see [Column config](https://github.com/Pollyfun/ViewHandler/wiki/Column-config).
```javascript
viewConfig.addColumns([
  { title: 'country', type: COLUMN.DROPDOWN }
]);
```
`columns` an array of column config objects.<br>
[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Dropdown.Single/Example.html)

<a name="functions-addFilter" href="View-config#wiki-functions-addFilter">#</a><b>addFilter</b>(<i>fieldName, filterValue</i>)<br>
Used on a column of type DROPDOWN or DROPDOWN_MULTIPLE to preselect some values in the filter.
```javascript
viewConfig.addFilter('country', ['Canada', 'France']);
viewConfig.addFilter('formating', 'red');
```
`fieldName` the title of the column.<br>
`filterValue` a value or an array of values.<br>
[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Advanced.CssRules/Example.html)

<a name="functions-addCss" href="View-config#wiki-functions-addCss">#</a><b>addCss</b>(<i>css</i>)<br>
Add a css file to be used with the grid.
```javascript
viewConfig.addCss('Examples/Wiki/Advanced.CssRules/Example.css');
```
`css` the path to a css-file.<br>
[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Advanced.CssRules/Example.html)

<a name="functions-setDbPath" href="View-config#wiki-functions-setDbPath">#</a><b>setDbPath</b>(<i>dbPath</i>)<br>
Saving a custom path. Can be used by the interface code (local.js/domino.js/etc) for anything that requires it (like excel-export).
```javascript
viewConfig.setDbPath('some/file/path'); 
```
`dbPath` a path.<br>

<a name="functions-getDbPath" href="View-config#wiki-functions-getDbPath">#</a><b>getDbPath</b>(<i></i>)<br>
Retrieves the custom path.
```javascript
viewConfig.setDbPath(); 
```

# <a name="header-callbacks" href="View-config#wiki-header-callbacks">#</a> Callbacks
  
<a name="callback-convertDisplayValue" href="View-config#wiki-callback-convertDisplayValue">#</a><b>convertDisplayValue</b>(<i>columnInfo, cfgValues, optUnid</i>)<br>
Used to override the display value in a cell. Returns the new value.
```javascript
viewConfig.convertDisplayValue = function (columnInfo, cfgValues) {
  if (columnInfo.getTitle() === 'startdate') {
    return cfgValues.display.toUpperCase();
  }
}
```  
`columnInfo` A columnInfo object. Use getTitle() for matching.<br>
`cfgValues` Contains the data for the cell (display, sort, filter values etc)<br>
`optUnid` Optional Domino-specific parameter.<br>
[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Advanced.OverrideDisplayValue/Example.html)

<a name="callback-convertFilterOptionText" href="View-config#wiki-callback-convertFilterOptionText">#</a><b>convertFilterOptionText</b>(<i>dropFilter, filterValue, filterText, selected</i>)<br>
Used to override the visible value in a dropdown entry. Returns the new value.
```javascript
viewConfig.convertFilterOptionText = function (dropFilter, filterValue, filterText, selected) {
  var columnInfo = dropFilter.getColumnInfo();
  var overrideText = filterValue;
  if (columnInfo.getTitle() === 'startdate') {
    if (filterValue === '12' || filterValue === '01' || filterValue === '02')
      return 'Winter: ' + filterText;
    else if (filterValue === '03' || filterValue === '04' || filterValue === '05')
      return 'Spring: ' + filterText;
    else if (filterValue === '06' || filterValue === '07' || filterValue === '08')
      return 'Summer: ' + filterText;
    else if (filterValue === '09' || filterValue === '10' || filterValue === '11')
      return 'Autumn: ' + filterText;
  }
};
```
`dropFilter` A dropFilter object. Use getColumnInfo().getTitle() for matching.<br>
`filterValue` The value of the entry.<br>
`filterText` The text of the entry. This is overridden here.<br>
`selected` true if the entry is currently selected.<br>
[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Advanced.OverrideFilterOption/Example.html)

<a name="callback-handleFilterOptions" href="View-config#wiki-callback-handleFilterOptions">#</a><b>handleFilterOptions</b>(<i></i>)<br>
Called after the dropdown entries have been created, but before they are rendered.
Here manipulation can be done to the entries, even adding new entries or removing existing ones.
// after the filter options has been filled in, but before the bootstrap filters are refreshed
```javascript
viewConfig.handleFilterOptions= function (dropFilter) {
  var columnInfo = dropFilter.getColumnInfo();
  if (columnInfo.getTitle() === 'Produkt') {     
    var ctrl = dropFilter.getCtrl();
    for (var i = 0, l = ctrl.length; i < l; i++) { // loop entries
      var optionValue = ctrl.options[i].value;
      // do something
    }
  }
}
```  
`dropFilter` A dropFilter object. Use getColumnInfo().getTitle() for matching.<br>

<a name="callback-overrideActiveFilterValue" href="View-config#wiki-callback-overrideActiveFilterValue">#</a><b>overrideActiveFilterValue</b>(<i>dropFilter, value</i>)<br>
Overrides the value to be shown in the panel with all currently active filters.
```javascript
viewConfig.overrideActiveFilterValue = function (dropFilter, value) {
  if (dropFilter.getColumnInfo().getTitle() === 'startdate') {
    if (value === null)
      return value;
    var columnInfo = dropFilter.getColumnInfo();
    return getMonthFromNumber(value);
  }
};
```
`dropFilter` A dropFilter object. Use getColumnInfo().getTitle() for matching.<br>
`value` The text to be shown in the active filters panel. This is overridden here.<br>
[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Demo/Example.html)

<a name="callback-refreshSummary" href="View-config#wiki-callback-refreshSummary">#</a><b>refreshSummary</b>(<i></i>)<br>
Called after any filter has changed. Can be used to summarize rows in the active filters, and others things.
```javascript
viewConfig.refreshSummary = function() {
  var viewConfig = ViewHandler.getViewConfig();
  var qtyRows = viewConfig.qtyVisible;
  $('#summaryRows').text(qtyRows);

  var durationColumnTitle = ViewHandler.getColumnInfoFromTitle('duration').getTitle();
  var sql = 'SELECT SUM(CAST([' + durationColumnTitle + '] AS NUMBER)) AS [' + durationColumnTitle + '] FROM ' + viewConfig.dataStores[0].alias;
  if (viewConfig.where !== '')
    sql += ' WHERE ' + viewConfig.where;
  var queryResult = ViewHandler.query(sql);
  var summaryDuration = queryResult[0][durationColumnTitle];
  $('#summaryDuration').text(summaryDuration);
}
```
[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Advanced.Summary/Example.html)

<a name="callback-refreshBackgroundRows" href="View-config#wiki-callback-refreshBackgroundRows">#</a> <b>refreshBackgroundRows</b>(<i></i>)<br>
Called after any filter has changed. Can be used to to change the background of the grid.<br>
In this case every second row get's the class 'evengroup' added. This can be used by the css to give even rows a different look than odd rows.

```javascript
// return true if row backgrounds were handled
viewConfig.refreshBackgroundRows = function () {
  var view = ViewHandler.getIframeDocument().defaultView || ViewHandler.getIframeDocument().parentWindow;
  var docBody = ViewHandler.getIframeDocument().body;
  $(docBody).find('#data-content ul.normal').removeClass('evengroup evenrow');
      var lastDocId = '';
      var useColor1 = false;
      $(docBody).find('#data-content ul.normal').each(function () {
         if (useColor1 == true)
            $(this).addClass('evengroup');
         useColor1 = !useColor1;   // alternate
      });
  return true;
}
```

<a name="callback-refreshProgress" href="View-config#wiki-callback-refreshProgress">#</a> <b>refreshProgress</b>(<i></i>)<br>
When the data-retrieval is done with a sequence of calls to the backend, this function is triggered after each data chunk has been received. It can be used to show the progress to the user.

```javascript
viewConfig.refreshProgress = function(qtyRows) {
  console.info(qtyRows + ' rows loaded')
}
```

<a name="callback-preprocessData" href="View-config#wiki-callback-preprocessData">#</a> <b>preprocessData</b>(<i></i>)<br>
Called after the data from the datasources has been retrieved. Here SQL can be used to manipulate the data before it's used in the grid.
```javascript
// return true if row backgrounds were handled
viewConfig.preprocessData = function () {
  var columnInfoGroupBy = ViewHandler.getColumnInfoFromTitle('name');
  var sql = ViewHandler.getSQLSelect();
  sql += ' FROM ' + viewConfig.dataStores[0].alias + ' GROUP BY [' + columnInfoGroupBy.getTitle() + ']';
  return sql;
}
```
[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/SQL.Preprocessing/Example.html)


<a name="callback-translateWord" href="View-config#wiki-callback-translateWord">#</a> <b>translateWord</b>(<i></i>)<br>
It receives a lngkey and returns the translation.
```javascript
viewConfig.translateWord = function(lngkey) {
  switch (lngkey) {
    case 'name':
      return 'Name';
    case 'country':
      return 'Country';
    case 'duration':
      return 'Duration';
    case 'formating':
      return 'Formating';
    case 'startdate':
      return 'Start date';
    default:
      return '((' + lngkey + '))';
  }
}
```
[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Advanced.Localization/Example.html)

# <a name="header-settings" href="View-config#wiki-header-settings">#</a> Settings

<a name="settings-configName" href="View-config#wiki-settings-configName">#</a><b>configName</b><br>
Contains the configName of the grid. This is set from the createView() function. Used to match with the correct configuration.
```javascript
function configureView(viewConfig) {
  console.info(viewConfig.configName);  // ie: Example.config
}
```

<a name="settings-skipSortArrows" href="View-config#wiki-settings-skipSortArrows">#</a><b>skipSortArrows</b><br>
Hides the column sort arrows.
```javascript
viewConfig.skipSortArrows = true;
```

<a name="settings-where" href="View-config#wiki-settings-where">#</a><b>where</b><br>
Read only. Returns the current 'WHERE' clause used when generating the grid.
```javascript
console.info(viewConfig.where);  // ie: ([country] = "Canada")
```

<a name="settings-orderBy" href="View-config#wiki-settings-orderBy">#</a><b>orderBy</b><br>
Read only. Returns the current 'ORDER BY' clause used when generating the grid.
```javascript
console.info(viewConfig.orderBy);  // ie: ORDER BY CASE WHEN [duration] = '' THEN '999999' ELSE [duration] END
```

<a name="settings-createFullDOM" href="View-config#wiki-settings-createFullDOM">#</a><b>createFullDOM</b><br>
Create all DOM rows immediately. Note that when theres hundreds or thousands of rows this can decrease performance substantially.
```javascript
viewConfig.createFullDOM = true;
```