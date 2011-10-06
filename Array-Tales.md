## Array Tales

Array tales provide sorting and merging of arrays as well as the 'in' operator to check if an element exists in an array.

All the array tales are used in the form `Ztal_Tales_Array.` followed by the name of the tale - see the examples for more info.

***

### sort

Sort an array

```xml
<span tal:define="sortedArray Ztal_Tales_Array.sort:sortMode,array" />
```

`sortMode` may be one of:

* regular - standard sort with no type conversion
* string - sort by comparing values as strings
* numeric - sort by comparing values as numbers
* localeString - string sort using the current locale
* natural - sort using a natural sorting algorithm
* none - don't sort, just pass back the array

***

### in

Tale for performing php's `in_array`. Returns a boolean true if a match is found.

```xml
<span tal:condition="Ztal_Tales_Array.in:needle,haystack" />
```

***

### intersect

Tale for performing php's `array_intersect` and `array_intersect_key`. Returns an array of all items in array1 that are also in array2.

```xml
<span tal:define="diff Ztal_Tales_Array.intersect:mode,array1,array2" />
```

`mode` can be one of:

* key - compare based on key
* value - compare based on values

***

### complement

Return an array of all items in array1 that are not in array2

```xml
<span tal:define="complement Ztal_Tales_Array.complement:mode,array1,array2" />
```

`mode` can be one of:

* key - compare based on key
* value - compare based on values

***

### union

Return an array of all items in array1 and all items in array2.

Note that if key mode is used, the php `+` operator is applied to merge the arrays (which prefers array1's value for a key that exists in both arrays) but the values are not compared and filtered for uniqueness. If value mode is selected, keys are discarded and the arrays merged using array_merge before filtered for uniqueness with array_unique.

```xml
<span tal:define="complement Ztal_Tales_Array.union:mode,array1,array2" />
```

`mode` can be one of:

* key - compare based on key
* value - compare based on values