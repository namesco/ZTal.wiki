## Content

* [Ztal_Table_Abstract](table-abstract)
* [Ztal_Table_Row](table-row)
* [Ztal_Table_Column](table-column)
* [Ztal_Table_Paginator](table-paginator)

## The Table Classes

ZTal provides a set of Table classes that work in a very similar way to the Zend_Form classes for Forms. First there is the Ztal_Table_Abstract class which you will subclass for each table you need (in the same way you would subclass Zend_Form). Alongside this class there are Row, Column and Paginator classes that you may subclass if you have a need to customise how the table classes behave - the Ztal_Table_Column classes being the most often subclassed as they handle the provision of data from a data provider (such as an array or object). Ztal_Table_Column subclasses can be considered similar to Zend_Form_Elements.

A Table consists of an instance of your Ztal_Table_Abstract subclass which holds a set of Ztal_Table_Column_Abstract subclass instances. The Ztal_Table_Abstract also holds an instance of Ztal_Table_Row which is used internally to collect the renderable data for each row from each column at rendering time. Before rendering, the Ztal_Table_Abstract subclass instance should be provided a data source (such as an array or an object) from which it fetches the data it needs for rendering. Lastly, if the table is to be paginated then the Ztal_Table_Abstract holds an instance of a Ztal_Table_Paginator_Abstract subclass to manage pagination.

## Working with arrays of data

The simplest use case for providing data to a Table is with an array structure. The array structure is expected to be an un-keyed array of keyed arrays with each array representing a row of values for named columns (the keys being the column names). A perfect example of this type of structure is data returned from a Zend_Db fetchAll statement.

An example data structure would look like this:

```php
<?php
$dataSource = array(
 array(
  'name' => 'bob',
  'age' => 25,
  'nationality' => 'british',
 ),
 array(
  'name' => 'jean',
  'age' => 37,
  'nationality' => 'french',
 ),
 array(
  'name' => 'simon',
  'age' => 40,
  'nationality' => 'american',
 ),
);
?>
```

As with a Zend_Form the definition of a table is created by subclassing. Ztal_Table_Abstract should be subclassed to override the _init method. This is the place to define various parameters such as the id for the table, the base url for the Action that manages the table and the default sort column. This is also where columns are added to the table and a paginator is setup. For instance:

```php
<?php
class Application_Table_Basic extends Ztal_Table_Abstract
{
	/**
	 * Setup the columns for the table.
	 *
	 * @return void
	 */
	protected function _init()
	{
		// Set defaults for the table as a whole
		$this->setId('basicTable');
		$this->setBaseUri('/default/index/table');

		// Setup the columns
		$this->appendColumn(new Ztal_Table_Column_Array('Name', 'name'));
		$this->appendColumn(new Ztal_Table_Column_Array('Age', 'age'));
		$this->appendColumn(new Ztal_Table_Column_Array('Nationality', 'nationality'));

		// Configure the paginator
		$paginator = new Ztal_Table_Paginator_Array();
		$paginator->setRowsPerPage(2);
		$this->setPaginator($paginator);
	}
}
?>
```

Here the Ztal_Table_Column_Array subclass is used for appending columns because we have an array data source (the same being true of the Ztal_Table_Paginator_Array subclass for pagination). The first parameter is the display string for the column's header row and the second parameter is the key name for the data to display in the field (see the example data array above). Note that no data is supplied to the table at this point.

The new Ztal_Table subclass is used in a controller where it should be instantiated and supplied any incoming parameters and a data source. The incoming parameters are passed over to allow the table to manage pagination and sorting. For example:

```php
<?php
// Create a table instance
$this->view->table = new Application_Table_Basic($this->getRequest()->getUserParams());

// set the data source for the table
$this->view->table->setDataSource($tableData);
?>
```

See the macro section for details on rendering tables.

Sorting is supported on array data sources and the sort need not be on the column that is used to provide data for rendering. The optional third parameter to the Ztal_Table_Column subclass constructors is an array of Zend_Config object with options. Passing the option of 'sortField' with a value of the name of the field in the array to sort on will activate the column as a sortable column. When there are one or more sortable columns in a table then the default sort column may be set using the Table's `setSortColumn` method.

```php
<?php
class Application_Table_Basic extends Ztal_Table_Abstract
{
	/**
	 * Setup the columns for the table.
	 *
	 * @return void
	 */
	protected function _init()
	{
		// Set defaults for the table as a whole
		$this->setId('basicTable');
		$this->setBaseUri('/default/index/table');

		// Setup the columns
		$this->appendColumn(new Ztal_Table_Column_Array(
			'Name', 'name'), array('sortField' => 'name'));
		$this->appendColumn(new Ztal_Table_Column_Array('Age', 'age'));
		$this->appendColumn(new Ztal_Table_Column_Array('Nationality', 'nationality'));

		// Set the default sort column
		$this->setSortColumn('Name');

		// Configure the paginator
		$paginator = new Ztal_Table_Paginator_Array();
		$paginator->setRowsPerPage(2);
		$this->setPaginator($paginator);
	}
}
?>
```

## Tables with arrays of Objects

It is also possible to use an array of Objects as the data source for a table. At its most basic, this works exactly like it would for arrays but using Ztal_Table_Column_Object instead of Ztal_Table_Column_Array:

```php
<?php
class Application_Table_Object extends Ztal_Table_Abstract
{
	/**
	 * Setup the columns for the table.
	 *
	 * @return void
	 */
	protected function _init()
	{
		// Setup the columns
		$this->appendColumn(new Ztal_Table_Column_Object('age', 'getAge'));
		$this->appendColumn(new Ztal_Table_Column_Object('height', 'getHeight'));

		// Set defaults for the table as a whole
		$this->setId('objectTable');
		$this->setBaseUri('/default/index/object-table');

		// Configure the paginator
		$paginator = new Ztal_Table_Paginator_Array();
		$paginator->setRowsPerPage(4);

		$this->setPaginator($paginator);
	}
}
?>
```

Note here that rather than supplying an array key name as above the second parameter is the name of the method to call on the object that will supply the data for the table cell. Also note that the Paginator subclass is still the Array version because it is an array of objects being managed.

Sorting needs to be specifically supported by the object being used as the data source. Each sort option should be a public method which accepts a single parameter (another instance of the same object type) and which returns the -1, 0, 1 response as any normal php sort method to represent less than, equal to and more than the supplied parameter. When specifying a column as sortable, the name of the method is provided as the value string.

```php
<?php
	public function sortByAge(Application_Model_Basic $otherItem)
	{
		$thisValue = $this->getAge();
		$otherValue = $otherItem->getAge();

		if ($thisValue == $otherValue) {
			return 0;
		}
		return ($thisValue > $otherValue) ? 1 : -1;
	}

?>
```

## Tables with Object structures of Objects

Sometimes rather than using arrays to hold sets of Objects it is better to develop an Object set management Object which can look after them all properly. It is possible to use such container objects with Ztal_Table with very few modifications. Firstly and at a minimum the container object must support the ArrayAccess Interface in order to be used at all as a dater source.

If you wish to paginate container objects then the container object must also support a public method called `slice` with two parameters: a start index and a count. Once `slice` has been called on the container object all references to the objects it contains should exclude any outside of the specified range.

When paginating container objects Ztal_Table_Paginator_Object should be used rather than Ztal_Table_Paginator_Array.

## Pre-paginating data sources

Sometimes rather than fetching all results and then slicing only the data needed for the current table page it is more efficient to fetch only the data needed in the first place. Examples of where this is a better option include db results and soap calls.

In order to retrieve the current start index and slice size the paginator can be requested from the table instance after creation and queried and when providing a data source a flag can be used to mark the data as pre-sliced. It is important to use the paginator method `setTotalRowCount`:

```php
<?php
// Create a table instance
$table = new Application_Table_Basic($this->getRequest()->getUserParams());

// Fetch the paginator and query the current page and the number of rows per page
$paginator = $table->getPaginator();
$paginator->setTotalRowCount(20);
$pageNumber = $paginator->getCurrentPage();
$rowsPerPage = $paginator->getRowsPerPage();

// set the data source for the table, marking it as pre-paginated
$table->setDataSource($tableData, true);
?>
```

