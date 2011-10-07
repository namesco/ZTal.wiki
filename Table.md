## Content

* [Table classes](table-classes)
* [The Table macro](table-macro)

# ZTal Tables

While Zend Framework has good support for creating Forms there is no similar support for the creation, sorting and pagination of tables. ZTal steps into the void by providing both a set of classes similar to Zend's Form classes and a macro to render them out with support for headers, pagination and sorting.

To be very clear, ZTal's table support does not include cell merging, mixing Form elements within tables or numerous other complex tasks. It is designed to handle the common-case - presenting sortable, paginated data in a table structure.

ZTal's table support is split (like any good MVC framework) into the M (model) and the V (view) parts. The model part is the classes that allow you to define a table abstractly, provide a data source and apply formatting / data conversion. The view part is the ZTal macro that renders the Table classes and, like the ZTal form macro, it is extensible to provide as much or as little support as you need.