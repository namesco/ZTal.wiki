## Ztal Table Row

Ztal_Table_Row instances represent the current row as it is being rendered. One instance of the class is re-used for all rows of the table and the instance is almost exclusively used by the Table macro and any custom cell / row replacement macros you may write. Please see the [Table macro](table-macro) documentation for more details.

***

### __construct (&array, &array) : void

The constructor. The two parameters are references to a Ztal_Table_Abstract subclass's column array and key index.

***

### offsetExists (mixed) : boolean

Supports the ArrayAccess Interface. If a column with the specified keyName (offset) exists then this method returns true.

***

### offsetGet (mixed) : mixed : throws OutOfBoundsException

Supports the ArrayAccess Interface. Returns the data to be rendered for the specified column keyName. Throws an OutOfBoundsException if the column doesn't exist.

***

### offsetSet (mixed, mixed) : void : throws Exception

Supports the ArrayAccess Interface. This method throws an Exception because the data content of a row instance is read-only.

***

### offsetUnset (mixed, mixed) : void : throws Exception

Supports the ArrayAccess Interface. This method throws an Exception because the data content of a row instance is read-only.

***

### count () : int

Supports the Countable Interface. Returns the number of columns.

***

### current () : mixed

Supports the Iterator Interface. Returns the data value for the current column.

***

### key () : mixed : throws OutOfBoundsException

Supports the Iterator Interface. Returns the keyName of the current column. Throws OutOfBoundsException if the iterator moves past the last column.

***

### next () : void

Supports the Iterator Interface. Moves the iterator to the next column.

***

### rewind () : void

Support the Iterator Interface. Resets the iterator to the first column.

***

### valid () : boolean

Returns whether the current iterator offset is valid or out of bounds.

***

### setRowDataSource (mixed) : void

Sets the data source to be used by the row instance and, as a side effect, rewinds the current iterator state.

***

### getRowDataSource () : mixed

Return the data source being used by the row instance.