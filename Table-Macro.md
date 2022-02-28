## The Ztal Table Macro

The Table macro is used to render a Ztal\Table\Abstract subclass as a table within a template. All examples here assume you have already subclasses Ztal\Table\Abstract, created an instance of the subclass in an Action and handed the instance to the view.

## Basic usage

At its most basic, rendering a table is as simple as:

```xml
<tal:block metal:use-macro="ztal/table.xhtml/table" />
```

This will work if and only if the view variable that contains the table instance is called `table`. If you have named your instance variable something else you can easily use a define statement to map it within the macro call. It is also recommended to do a simple conditional check on the existence of the variable before calling the macro as this will catch possible errors more politely than crashing out trying to refer to a non-existent variable within the macro:

```xml
<tal:block
  tal:define="table myTable"
  tal:condition="exists:table"
  metal:use-macro="ztal/table.xhtml/table"
/>
```

### Controlling the styling of sort and page controls

The Table macro provides slots for customising both the sort ascending/descending and next/previous page controls. These work just like normal slots and are defined within the macro use block:

```xml
<tal:block
  tal:condition="exists:table"
  metal:use-macro="ztal/table.xhtml/table">
    <tal:block metal:fill-slot="sortAscending">&nbsp;/\&nbsp;</tal:block>
    <tal:block metal:fill-slot="sortDescending">&nbsp;\/&nbsp;</tal:block>
    <tal:block metal:fill-slot="previousPage">&nbsp;&lt;&lt;&nbsp;</tal:block>
    <tal:block metal:fill-slot="nextPage">&nbsp;&gt;&gt;&nbsp;</tal:block>
</tal:block>
```

Complex html, images etc. can be used within the slots to provide fully customised styling of the elements.

It is also possible to define whether both sort controls are always displayed for a sortable column or only the direction change control for the current sort column and the default sort direction for other sortable columns. By default the table **doesn't** show both arrows but this can be turned on using the define `showBothSortArrows`:

```xml
<tal:block
  tal:condition="exists:table"
  tal:define="showBothSortArrows string:1;"
  metal:use-macro="ztal/table.xhtml/table">
    <tal:block metal:fill-slot="sortAscending">&nbsp;/\&nbsp;</tal:block>
    <tal:block metal:fill-slot="sortDescending">&nbsp;\/&nbsp;</tal:block>
    <tal:block metal:fill-slot="previousPage">&nbsp;&lt;&lt;&nbsp;</tal:block>
    <tal:block metal:fill-slot="nextPage">&nbsp;&gt;&gt;&nbsp;</tal:block>
</tal:block>
```

### Controlling table layout

Parameters are available to control where the page controls display and whether the table's header row is rendered.

`showColumnHeaders` controls whether the header row is displayed for a table and can have a value of 0 or 1. The default is to show headers.

`paginatorLocation` controls where the page navigator is shown and can have values of 'top', 'bottom', 'both' or 'none'. The default is to show the page control at the top of the table. Note that the paginator doesn't show if there is only one page of data.

```xml
<tal:block
  tal:condition="exists:table"
  tal:define="
    showBothSortArrows string:1;
    showColumnHeaders string:1;
    paginatorLocation string:bottom;
  "
  metal:use-macro="ztal/table.xhtml/table">
    <tal:block metal:fill-slot="sortAscending">&nbsp;/\&nbsp;</tal:block>
    <tal:block metal:fill-slot="sortDescending">&nbsp;\/&nbsp;</tal:block>
    <tal:block metal:fill-slot="previousPage">&nbsp;&lt;&lt;&nbsp;</tal:block>
    <tal:block metal:fill-slot="nextPage">&nbsp;&gt;&gt;&nbsp;</tal:block>
</tal:block>
```

### Custom Cells

Often the majority of the columns in a table just need to display static content while one or two will require more complex formatting, links etc. In this case, the best approach is to define a replacement cell macro for each cell needing one - leaving the rest to be rendered by the default macro.

Specifying which cells use which custom macro is done through the `cellMacroNames` define. This expects a key/value pair array where each key is the column nameKey and each value is the full relative path to the macro to use for the cell. While it is possible to pass the key/value array in from the controller this is just messy and breaks the MVC boundaries so the best approach is to build the array using json and the `Ztal\Tales\Generic.fromJsonString` tale:

```xml
<tal:block
  tal:condition="exists:table"
  tal:define="
    cellMacroNames Ztal\Tales\Generic.fromJsonString:{
      'accountNumberColumn':'accountNameMacro',
      'valueCol':'some/other/file.xhtml/valueMacro'
    }
  "
  metal:use-macro="ztal/table.xhtml/table"
/>
```

Here both the 'accountNumberColumn' column and the 'valueCol' column will have custom macros (the former being in the same file, the latter being in a different file) while any other column in the table will use the default macro.

The custom cell macros have access to the data to be rendered in a var called 'column' as well as access to the row object, in a var called 'row', being used to render the whole row. This means a cell macro can actually render data from any column or, if it needs to, ask the row object for its data source (using the [getRowDataSource() method](https://github.com/namesco/ZTal/wiki/table-row#getrowdatasource---mixed)) and gather additional data directly.
```xml
<td metal:define-macro="myCustomCell" tal:attributes="class string:${columnClass}" >
   <!-- Create an 'item' variable containing the actual object for the current row -->
   <tal:block tal:define="item row/getRowDataSource">
      <!-- Create condition based on 2 object/item properties -->
      <div tal:condition="php:item.getStartDate() != null AND item.getEndDate() != null"
        tal:content="column" />
   </tal:block>
</td>
```
### Custom Rows and Paginators

It is possible to replace many parts of the default table macro with custom components. The paginator and row macros can be replaced completely and the cell macro can be replaced on a per-column basis.

Replacing the paginator macro is done by naming an alternative in the `paginatorMacroName` define. A full path relative to one of the defined macro paths will be needed, including the name of the macro:

```xml
<tal:block
  tal:condition="exists:table"
  tal:define="
    paginatorLocation string:bottom;
    paginatorMacroName string:path/to/my/macro.xhtml/paginatorMacroName;
  "
  metal:use-macro="ztal/table.xhtml/table"
/>
```

Note that the `paginatorLocation` define still controls if and where the paginator macro is rendered.

See the source code for the table macro for details on how it works and for tips on how to write a replacement.

Replacing the row macro works in the same manor as the paginator macro by specifying a full path in the `rowMacroName` define. The row macro is responsible for rendering each cell in a row and details of how it works are available in the source code for the row macro. Note that if the row macro is replaced then the support for specifying overrides for individual cell macros will be lost unless it is implemented in the replacement macro.

