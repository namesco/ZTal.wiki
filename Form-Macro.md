## The Form Macro

The ZTal form macro accepts a Zend_Form or Ztal_Form subclass and will render it. The variable containing the form instance is expected to be called `form`:

```xml
<tal:block metal:use-macro="ztal/form.xhtml/talForm" />
```

If the var holding the form is not called `form` then it can be defined within the block and it is also a good idea to check the var exists before calling the macro to prevent messy error situations:

```xml
<tal:block
  tal:condition="exists:exampleForm"
  tal:define="form exampleForm"
  metal:use-macro="ztal/form.xhtml/talForm" />
```

### Controlling error display

The form macro will accept a define called `errorDisplayMode` that controls where and even if errors from the form instance are displayed. The options are: 'header', 'inline', 'both', 'none'. The default mode is 'header'.

Furthermore, defines `headerErrorMacro` and `elementErrorMacro` allow for supplying a replacement macro for rendering header and inline errors respectively.

### HTML between elements

Often there is a need to group form elements together and provide layout or content around them. Within the Model (which, in this case, would be the Zend/Ztal_Form instance) the elements should be grouped together using a displayGroup element which will have a name. Within the Form macro each displayGroup gains 2 slots - a pre-group slot and a post-group slot - which are rendered before and after the group respectively. The names of these slots are based on the displayGroup element name: displayGroupName-preSlot and displayGroupName-postSlot.

The slots are filled exactly like any other PHPTAL slot, within the macro use block. For instance, the following form has a displayGroup called 'options':

```xml
<tal:block metal:use-macro="ztal/form.xhtml/talForm">
  <tal:block metal:fill-slot="options-preSlot">
    <h2>The Options</h2>
  </tal:block>
</tal:block>
```

### Custom element and group macros

A custom macro can be specified for each element in a form when the elements are defined by supplying the 'macro' attribute with the path to the macro to use as the value. This option is best when a single element needs rendering in a particular way.

If the default element and group macros do not provide the output required, custom replacements can be defined using defines `singleElementMacro` and `displayGroupMacro`. Note that this level of macro replacement is an advanced technique and there are often alternatives (such as pre- and post-group slots and per-element macros).