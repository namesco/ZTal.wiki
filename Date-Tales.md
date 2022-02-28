## Date Tales

Date Tales provide basic date related template functionality. Currently they provide current date comparisons. This allows for template elements that for example, activate after, before or between specified dates.

All the generic tales are used in the form `Ztal\Tales\Date.` followed by the name of the tale - see the examples for more info.

***

### after

Return boolean true if current date & time is after the given date. Note the given date is *inclusive* (so 2022-01-01 means any date & time from midnight on the 1st onwards).

```xml
<div tal:condition="Ztal\Tales\Date.after:string:2022-01-01">
    date-conditional-content
</div>
```

***

### before

Return boolean true if current date & time is before the given date.

```xml
<div tal:condition="Ztal\Tales\Date.before:string:2022-01-30">
    date-conditional-content
</div>
```

***

### between

Return boolean true if current date & time is between the given dates. The first date string is the `from` date, and the second the `to` date. Note the given dates are *inclusive* (so 2022-01-01 to 2022-01-30 also includes *all* of the first and *all* of the 30th).

```xml
<div tal:condition="Ztal\Tales\Date.between:string:2022-01-01,string:2022-01-30">
    date-conditional-content
</div>
```

To effectively restrict the check to within a single day, the following example could be used:

```xml
<div tal:condition="Ztal\Tales\Date.between:string:2022-01-15,string:2022-01-15">
    date-conditional-content
</div>
```

***

### Date handling notes

Date strings should be specified in the `yyyy-mm-dd` format though technically any `DateTime` parsable string can be provided. They are then converted into a DateTime instance internally and then to timestamps for comparison.