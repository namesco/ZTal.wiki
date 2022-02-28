## Translation Tales

The translation tales support working with translations - including providing support for plurals and translating arrays of content.

All the translation tales are used in the form `Ztal\Tales\Translation.` followed by the name of the tale - see the examples for more info.

***

### plural

Provide different translation keys depending on a numeric quantity

```xml
<span i18n:translate="Ztal\Tales\Translation.plural:singularKey,pluralKey,countVariable" />
```

You can provide additional translation keys and the last parameter will always be interpreted as the count. However, most languages only support a singular and a plural key. Check out the gettext and Zend_Translate documentation for more details on plurals.

In most languages the word used to represent the singular is different from that representing the multiple or the zero quantity. For example:

* 0 houses
* 1 house
* n houses

Some languages such as Polish have multiple plurals while other, such as french, use the singular version for 0 items (0 maison, 1 maison, 2 maisons).

***

### translateArrayValues

```xml
<span tal:define="translatedArray Ztal\Tales\Translation.translateArrayValues:originalArray" />
```

Use each of the values in the supplied array as a translation key and return an array with each key translated.