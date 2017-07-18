## Domino backend

Domino views can easily be shown in the ViewHandler grid. 

### Flat view

Follow the Hello world example. Then include the domino.js interface file on the page (instead of local.js)
```javascript
<script src="../../../Scripts/Interface/domino.js"></script>
```

In a separate javascript-file, add the path and the viewname or the viewalias.
Here you can also configure the columns (optional). The title tag matches the title of the column.
The column widths are automatically extracted by using ReadDesign, but can be overridden with the width tag.

```javascript
function configureView(viewConfig) {
   if (viewConfig.configName === 'Example.config') {
      viewConfig.addDataStore('/demos/xpages.nsf/xsp Core Controls view');

      viewConfig.addColumns([
         { title: ' ', type: COLUMN.HIDDEN },
         { title: 'Date', type: COLUMN.LABEL, sort: true, sortOrder: 'descending' },
         { title: 'Author', type: COLUMN.DROPDOWN },
         { title: 'Subject', type: COLUMN.LABEL },
         { title: 'category', type: COLUMN.DROPDOWN, width: 140 },
         { title: 'test control', type: COLUMN.LABEL, width: 240 }
      ]);
   }
}
```

### Restrictocategory

It's possible to filter on a category in a categorized view. This is done by providing the filter value when adding the datastore.

```javascript
function configureView(viewConfig) {
   if (viewConfig.configName === 'Example.config') {
      viewConfig.addDataStore('/demos/xpages.nsf/AuthorView', 'Dean Koontz');
   }
}
```
Domino examples can be seen [here](https://github.com/Pollyfun/ViewHandler/wiki/Examples---Domino).