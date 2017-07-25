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

# <a name="header-column-config" href="Column-config#wiki-header-column-config">#</a> Column config

Example usage:

```javascript
  viewConfig.addColumns([
    { title: 'country', type: COLUMN.DROPDOWN_MULTIPLE },
    { title: 'formating', type: COLUMN.DROPDOWN },
    { title: 'duration', numSort: true },
    { title: 'startdate', altSort: true }
  ]);
```

<a name="column-title" href="Column-config#wiki-column-title">#</a> <b>title</b>

A unique string identifier for the column. This is required if the column is going to be configured in any way.
When using a Domino backend, this value must match the column title of the view.

<a name="column-type" href="Column-config#wiki-column-type">#</a> <b>type</b>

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

[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Basic.LabelHidden/Example.html)

<a name="column-width" href="Column-config#wiki-column-width">#</a> <b>width</b>


The width of the column in pixels. When it's not defined, a default column width of 100px is used.
When using a Domino backend, the width of the columns are automatically extracted from the view and used.
<br>[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Basic.ColumnWidth/Example.html)

<a name="column-totals" href="Column-config#wiki-column-totals">#</a> <b>totals</b>

`true` Creates a totals row at the bottom of the grid. The content of the visible cells of the column are summarized.
<br>[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Advanced.Totals/Example.html)

<a name="column-sort" href="Column-config#wiki-column-sort">#</a> <b>sort</b>

`true` Make this the default sort column.
<br>[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Basic.InitialSort/Example.html)

<a name="column-numSort" href="Column-config#wiki-column-numSort">#</a> <b>numSort</b>

`true` Use numerical sorting.
<br>[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Basic.NumericSort/Example.html)

<a name="column-sortDescending" href="Column-config#wiki-column-sortDescending">#</a> <b>sortDescending</b>

`true` Sort this column descending by default.
<br>[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Basic.DescendingSort/Example.html)

<a name="column-altSort" href="Column-config#wiki-column-altSort">#</a> <b>altSort</b>

`true` Sorting a column on a different value than what's shown. This value must be present in the cell data.
<br>[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Advanced.AltColumnSort/Example.html)

<a name="column-altFilter" href="Column-config#wiki-column-altFilter">#</a> <b>altFilter</b>

`true` For alternative sorting of entries in a dropdown filter.
<br>[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Dropdown.AltSort/Example.html)

<a name="column-search" href="Column-config#wiki-column-search">#</a> <b>search</b>

`true` Can be used when the type is `COLUMN.DROPDOWN`. Creates a input field for text searches at the top of the dropdown filter when it's open.
<br>[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Demo/Example.html)

<a name="column-lngkey" href="Column-config#wiki-column-lngkey">#</a> <b>lngkey</b>

A string value. Can be used for custom localization logic (not built-in).
<br>[Example](https://pollyfun.github.io/ViewHandler/ViewHandler/Examples/Wiki/Advanced.Localization/Example.html)

<a name="column-flag1" href="Column-config#wiki-column-flag1">#</a> <b>flag1</b>

Optional setting to be used as desired.

<a name="column-flag2" href="Column-config#wiki-column-flag2">#</a> <b>flag2</b>

Optional setting to be used as desired.

<a name="column-tag" href="Column-config#wiki-column-tag">#</a> <b>tag</b>

Deprecated. Optional setting to be used as desired.

<a name="column-link" href="Column-config#wiki-column-link">#</a> <b>link</b>

Deprecated. `true` Creates a link to the document. Used only for Domino backends.

<a name="column-itemName" href="Column-config#wiki-column-itemName">#</a> <b>itemName</b>

Deprecated.
