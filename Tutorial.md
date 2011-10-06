## Overview

Included in the ZTal package is an example website that demonstrates a number of the capabilities of ZTal. The example site is found in the ‘example’ folder within the ZTal package and has the following basic structure:

* application – the standard Zend Framework application directory.
* tal – a location for the PHPTAL cache, custom Tale classes and shared template macros.
* web – the ‘root’ of the website. Can be renamed as ‘html’ or ‘www’ etc. to your preference.
* zendCache – a directory used by Zend_Cache when using file-based caching.

Looking first at the ‘web’ directory this contains nothing but the standard Zend Framework dispatcher in the form of an index.php file as well as a .htaccess file needed by Apache to rewrite all urls to the dispatcher. For more information on setting up basic Zend Framework rewrite rules for Apache and other web servers, please see the [Zend Framework document](http://framework.zend.com/manual/en/project-structure.rewrite.html) on the subject. The web directory should be the ‘document root’ for your web server as nothing outside of this folder should be accessible. In Apache this is set either within your httpd.conf file or within a VirtualHost using the [DocumentRoot](http://httpd.apache.org/docs/current/mod/core.html#documentroot) directive.

Next taking at look at the ‘application’ directory you should recognise the standard layout for an MVC Zend framework application with module support. We will cover this folder and the various files it contains further down.

The ‘tal’ folder is specific to ZTal (and can actually exist anywhere you want within your application). It has folders for the PHPTAL cache (for compiled templates) as well as a location for custom Tale php files and shared template files such as macros. **Please check the write permissions on the ‘cache’ directory because it must be writable by the web server**.

Lastly, the ‘zendCache’ folder is basically empty (other than a placeholder file) until the example site is first accessed. **It must also be writable by the web server** and is used by Zend_Cache_File to cache translation and localisation data.

Having set the correct permissions on the cache folders, setup your webserver document root and, if needed, updated the rewrite rules needed by Zend Framework, you should now be able to view the example website in your browser.

## Loading ZTal into a Zend Framework application

In order to load ZTal into a Zend Framework application you need to add some code to your Bootstrap.php file and, optionally but recommended, add some configuration options to your application configuration file.

Taking a look first at the Bootstrap.php file, here is an example function that will load and configure ZTal based on options in the application configuration file:

```
<?php
protected function _initZtal()
{
	//configure an autoload prefix for Ztal
	Zend_Loader_Autoloader::getInstance()->registerNamespace('Ztal');
	
	//register the Ztal plugin
	$plugin = new Ztal_Controller_Plugin_Ztal($this->getOption('ztal'));
	Zend_Controller_Front::getInstance()->registerPlugin($plugin);
}
?>
```

The function first registers a ‘Ztal’ namespace with the standard autoloader before then creating and registering the Ztal plugin. When created, the plugin is passed settings from the application.[xml|ini] file loaded by the bootstrap within the ‘ztal’ section. If you didn’t wish to pass in a configuration from the settings file you could supply any Zend_Config or array instance with the settings you wish.

To accompany the above function, some settings are needed in the application.xml file. This is found in the application/configs folder. Within this file in the production section, the following settings can be found:

```xml
<ztal cachePurgeMode="0" highlightFailedTranslations="0" compressWhitespace="1">
	<cacheDirectory><zf:const zf:name="APPLICATION_PATH" />/../tal/cache</cacheDirectory>
	<globalTemplatesDirectory><zf:const zf:name="APPLICATION_PATH" />/../tal/templateFragments</globalTemplatesDirectory>
	<customModifiersDirectory><zf:const zf:name="APPLICATION_PATH" />/../tal/customModifiers</customModifiersDirectory>
</ztal>
```

Briefly, the template cache is not purged before rendering, failed translations don’t get highlighted with a ‘**’ prefix and whitespace in the rendered output is compressed. The location for saving compiled templates is set to the tal/cache folder and the global templates directory and custom modifiers directories are also set to folders within the /tal/ folder. These settings are good for a production release of your code.

In the development section the whitespace compression has been turned off and the highlighting of failed translations has been turned on to help with the development process.

Using Ztal within a Zend Framework application
Zend MVC applications have both Layout and Views and we will focus on each in turn. In both cases, however, the template files have ‘xhtml’ file extensions rather than the normal phtml extension used by ZF because they contain XML/XHTML rather than a mix of PHP and HTML.

## Layouts

The example layout template can be found in the application/layouts/scripts folder and has been called layout.xhtml. This is changeable just like with a normal Zend app and, in this example, the specification of the default layout file is is the `_initBasicConfig()` function of the Bootstrap.php file. The layout file you wish to use at any time can be changed with the normal Zend Controller `setLayout()` function. The layout template looks as follows:

```xml
<tal:block xmlns="http://www.w3.org/1999/xhtml" xmlns:tal="http://xml.zope.org/namespaces/tal">
	<tal:block tal:content="structure doctype" />
	<html xmlns="http://www.w3.org/1999/xhtml">
		<head>
			<meta http-equiv="X-UA-Compatible" content="IE=IE8" />
			<tal:block tal:content="structure headTitle" />
			<tal:block tal:content="structure headMeta" />
			<tal:block tal:content="structure headScript" />
			<tal:block tal:content="structure headLink" />
			<tal:block tal:content="structure headStyle" />
		</head>
		<body>
			<tal:block tal:replace="structure viewContent" />
		</body>
	</html>
</tal:block>
```

Within a tal:block node used to setup the XML namespaces you will see the basic structure of an HTML document. The second line is where Ztal will automatically insert the correct doctype details for your page and each of the ‘structure’ tal:blocks within the HTML head node is comparable to a Zend_View_Helper of the same name – inserting the page title, metadata, script links, style links and then, finally, in-page styles. The remaining unusual node, the ‘structure viewContent’ tal:block is vital as it tells Ztal where to insert the rendered content from your View.

## Views, Controllers and Forms

Ztal views work exactly the same as Zend views: they are found in the same place and you assign variables to them in the same way. Taking a look at the IndexController in the modules/default/controllers directory the `indexAction()` function should be easily recognisable to anyone who has used Zend Controllers and Zend Forms. The view template associated with the indexAction is in the usual place in the views/scripts/index/ directory of the module – the only difference being the xhtml extension. This action and associated view template give a brief example of how to setup and assign a Ztal_Form and how to set the view page title. The Ztal_Form instance can be found in the application/forms directory and, other than being a child of Ztal_Form instead of Zend_Form it should be easily recognisable. Note, however, that no styling or other rendering-specific details are configured in the Form as this is not the place to do so in a true MVC application.

The view template should look something like this:

```xml
<tal:block
  xmlns="http://www.w3.org/1999/xhtml"
  xmlns:tal="http://xml.zope.org/namespaces/tal"
  xmlns:metal="http://xml.zope.org/namespaces/metal"
  xmlns:i18n="http://xml.zope.org/namespaces/i18n"
  xmlns:phptal="http://phptal.org/ns/phptal"
>
	<h1 i18n:translate="string:helloWorld" />
	<tal:block tal:condition="exists:exampleForm" tal:define="form exampleForm" metal:use-macro="ztal/form.xhtml/talForm">
		<tal:block metal:fill-slot="coolCheckboxGroup-preSlot">
			<h2>Some cool checkboxes</h2>
			<div>Please tick these if you want to!</div>
		</tal:block>
	</tal:block>
</tal:block>
```

As with the Layout above, the outer tal:block is simply a wrapper to allow defining of the XML namespaces. Following this we go straight into the body content (the HTML page structure having been setup by the layout, above) and we have an H1 node with translated content (see below). Next we have a tal:block being used to render a form using the form macros in Ztal. Forms, just like in Zend, can have element groups and in Ztal each group can have defined static HTML content both before (groupName-preSlot) and after (groupName-postSlot) it. Here we see a ‘fill-slot’ for some static content before the ‘coolCheckboxGroup’ element group being defined.

## Translation

Both Zend Framework and PHPTAL support translation but do so in different ways. Ztal unifies the two to allow for a single, seamless support for translation using one set of translation dictionaries. In the example application, translation is configured in the Bootstrap `_initTranslationService()` function to load a gettext translation dictionary from the languages directory in the application directory. More information on gettext is available on the web and is covered both in the Zend and PHPTAL documentation. While PHPTAL usually uses the PHP gettext support Zend does not and Ztal leverages the Zend translation support framework and so also does not need native gettext support within PHP in order to work. Ztal will support all the translation options Zend provides – as long as the translation class instance you create is stored in the Zend_Registry with the name of ‘Zend_Translate’ (just like you would do to allow Zend_Form, Zend_Locale and other Zend classes to make use of the translation facility).

When Ztal finds a translation instance in the registry it will configure itself with translation support. At this point, the i18n namespace in PHPTAL is available and can be used as documented on the PHPTAL website. In addition to the normal i18n support in Zend and PHPTAL, Ztal’s form macros will translate all labels, including select options. When highlighting of failed translations is turned on in the settings, all translation keys that cannot be found will be shown with a prepended ‘**’ to make it clear which keys are missing from the translation dictionary.

## Where next?

The example only scratches the surface of what can be done with Ztal. We are busy writing documentation as fast as we can to provide a full breakdown of the facilities available but until we are done the best place to look is the Ztal source code itself. The source code should be found within the Ztal directory in the PEAR directory on your system and all the source is fully PHPDoc documented. We should also be in the #ztal irc channel on freenode during normal UK working hours.