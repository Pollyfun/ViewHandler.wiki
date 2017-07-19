* <a href="#wiki-header-callbacks">**Callbacks**</a>
  * <a href="#wiki-callback-convertDisplayValue">convertDisplayValue</a>
  * <a href="#wiki-callback-convertFilterOptionText">convertFilterOptionText</a>
  * <a href="#wiki-callback-handleFilterOptions">handleFilterOptions</a>
  * <a href="#wiki-callback-overrideActiveFilterValue">overrideActiveFilterValue</a>
  * <a href="#wiki-callback-refreshSummary">refreshSummary</a>
  * <a href="#wiki-callback-refreshBackgroundRows">refreshBackgroundRows</a>

# <a name="header-callbacks" href="API#wiki-header-callbacks">#</a> Callbacks
  
<a name="callback-convertDisplayValue" href="API#wiki-callback-convertDisplayValue">#</a><b>convertDisplayValue</b>(<i>columnInfo, cfgValues, optUnid</i>)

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
[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Advanced.Totals/Example.html)

  <a name="callback-convertFilterOptionText" href="API#wiki-callback-convertFilterOptionText">#</a><b>convertFilterOptionText</b>(<i>dropFilter, filterValue, filterText, selected</i>)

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
`dropFilter` A columnInfo object. Use getTitle() for matching.<br>
`filterValue` Contains the data for the cell (display, sort, filter values etc)<br>
`filterText` Optional Domino-specific parameter.<br>
`selected` Optional Domino-specific parameter.<br>
[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Advanced.Totals/Example.html)

  <a name="callback-handleFilterOptions" href="API#wiki-callback-handleFilterOptions">#</a><b>handleFilterOptions</b>(<i></i>)

```javascript
// after the filter options has been filled in, but before the bootstrap filters are refreshed
viewConfig.handleFilterOptions= function (dropFilter) {
  var columnInfo = dropFilter.getColumnInfo();
  if (columnInfo.getTitle() === 'Produkt') {     
    var ctrl = dropFilter.getCtrl();
    for (var i = 0, l = ctrl.length; i < l; i++) { // loop entries
      var optionValue = ctrl.options[i].value;
      ... do something ...
    }
  }
}
```  
`dropFilter` A columnInfo object. Use getTitle() for matching.<br>
[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Advanced.Totals/Example.html)

  <a name="callback-overrideActiveFilterValue" href="API#wiki-callback-overrideActiveFilterValue">#</a><b>overrideActiveFilterValue</b>(<i></i>)

```javascript

```  
`columnInfo` A columnInfo object. Use getTitle() for matching.<br>
`cfgValues` Contains the data for the cell (display, sort, filter values etc)<br>
`optUnid` Optional Domino-specific parameter.<br>
[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Advanced.Totals/Example.html)

  <a name="callback-refreshSummary" href="API#wiki-callback-refreshSummary">#</a><b>refreshSummary</b>(<i></i>)

```javascript

```  
`columnInfo` A columnInfo object. Use getTitle() for matching.<br>
`cfgValues` Contains the data for the cell (display, sort, filter values etc)<br>
`optUnid` Optional Domino-specific parameter.<br>
[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Advanced.Totals/Example.html)

  <a name="callback-refreshBackgroundRows" href="API#wiki-callback-refreshBackgroundRows">#</a> ViewHandler.<b>refreshBackgroundRows</b>(<i></i>)

```javascript

```  
`columnInfo` A columnInfo object. Use getTitle() for matching.<br>
`cfgValues` Contains the data for the cell (display, sort, filter values etc)<br>
`optUnid` Optional Domino-specific parameter.<br>
[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Advanced.Totals/Example.html)
