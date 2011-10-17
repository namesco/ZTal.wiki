## Content

* [Ztal_Form](ztal-form)
* [Form macro](form-macro)

## ZTal Forms

ZTal supports the rendering of Zend Forms without the need to deal with Decorators. Forms are defined in the same way as for Zend_Form instances (the Model) while macros are responsible for rendering the output (including support for translation). Custom macros allow for control over the presentation of errors, individual elements or all elements (if needed) and displayGroups can be topped and tailed with custom html via slots.