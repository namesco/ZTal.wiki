## Form Tales

The Form tales are mainly used within the ZTal form macros to support rendering Zend_Form objects. However, they are available if you wish to replace some or all of the form macros with your own template code.

All the form tales are used in the form `Ztal_Tales_Form.` followed by the name of the tale - see the examples for more info.

***

### getAttrib

Fetch a named attribute from the supplied Zend_Form_Element

```xml
<input tal:attributes="maxlength Ztal_Tales_Form.getAttrib:element,attribute" />
```

***

### getElement

Fetch a named element from the supplied Zend_Form

```xml
<tal:block tal:define="element Ztal_Tales_Form.getElement:element,name" />
```

***

### getErrors

Fetch the errors for a named element from the supplied Zend_Form

```xml
<tal:block tal:define="element Ztal_Tales_Form.getErrors:form,elementName" />
```

***

### inputType

Determine the input field type for a Zend_Form_Element

```xml
<input tal:attributes="type Ztal_Tales_Form.inputType:element" />
```

***


### isDisplayGroup

Determine whether the current element is actually a display group

```xml
<fieldset tal:condition="Ztal_Tales_Form.isDisplayGroup:element"></fieldset>
```

***

### isFormElement

Determine whether the current element is a standard element such as input or select.

```xml
<input tal:condition="Ztal_Tales_Form.isFormElement:element" />
```

***

### isHiddenElement

Determine whether the current element is a hidden element.

```xml
<input tal:condition="Ztal_Tales_Form.isHiddenElement:element" />
```

***

### isButton

Determine whether the current element is a button element.

```xml
<button tal:condition="Ztal_Tales_Form.isButton:element" />
```

***

### isImageCaptcha

Determine whether the current element is an image captcha

```xml
<span tal:condition="Ztal_Tales_Form.isImageCaptcha:element" />
```

***

### isCaptcha

Determine whether the current element is an non-image captcha

```xml
<span tal:condition="Ztal_Tales_Form.isCaptcha:element" />
```

***

### isChecked

Determine whether the current option in a multiCheckbox should be checked.

```xml
<tal:block tal:define="checked Ztal_Tales_Form.isChecked:element,currentOption" />
```

***

### isDisabled

Determine whether the current element is disabled.

```xml
<tal:block tal:attributes="disabled Ztal_Tales_Form.isDisabled:element" />
```

***

### isInput

Determine whether the current element is an input element.

```xml
<input tal:condition="Ztal_Tales_Form.isInput:element" />
```

***

### isMultiCheckbox

Determine whether the current element is a multiCheckbox element.

```xml
<input tal:condition="Ztal_Tales_Form.isMultiCheckbox:element" />
```

***

### isRadio

Determine whether the current element is a radio element.

```xml
<input tal:condition="Ztal_Tales_Form.isRadio:element" />
```

***

### isCheckbox

Determine whether the current element is a checkbox element.

```xml
<input tal:condition="Ztal_Tales_Form.isCheckbox:element" />
```

***

### isSelect

Determine whether the current element is a select element.

```xml
<input tal:condition="Ztal_Tales_Form.isSelect:element" />
```

***

### isMultiSelect

Determine whether the current element is a multiSelect element.

```xml
<input tal:condition="Ztal_Tales_Form.isMultiSelect:element" />
```

***

### isTextarea

Determine whether the current element is a textarea element.

```xml
<textarea tal:condition="Ztal_Tales_Form.isTextarea:element" />
```

***

### showLabelBefore

Determine whether to show the label before the element.

```xml
<label tal:condition="Ztal_Tales_Form.showLabelBefore:element" />
```

***

### showLabelAfter

Determine whether to show the label after the element.

```xml
<label tal:condition="Ztal_Tales_Form.showLabelAfter:element" />
```

***

### getSlotContent

Fetch content for a possible slot of the supplied name (that does not need to exist)

```xml
<tal:block tal:define="slotContent Ztal_Tales_Form.getSlotContent:slotName" />
```

***

