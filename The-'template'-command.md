The 'template' command 

Synopsis
--------

Generic use :

    <div id="identifier" data-template="path/to/template"/>

The 'template' command loads the XTiger XML template specified in the `data-template` attribute (using Ajax) and replaces the host element content (a `<div>` in the synopsis) by the editor generated from the template transformation.

With optional `data-src` attribute :

    <div id="identifier" data-template="path/to/template" data-src="path/to/source/XML"/>

in addition, it will load the XML data specified by the `data-src` attribute into the editor.

Special syntax for in-place transformation of the full document :

    <body id="identifier" data-template="#">
       ...
    </body>

the syntax above transforms the content of the `<body>` element into an editor. Of course it only works if the document is an XTiger XML template. This only works on the `<body>` host element (see issue below _multiple editors inside a page_).

**Host element identifier** : you must set an `id` attribute on the host element, it will be used to target the generated editor into other AXEL-FORMS commands.

Issues
------

**Error messages**

When the template fails to load or to transform, or XML data fails to load, the command currently prints an error message using _alert_. Find a way to customize this.

**Multiple editors inside a page**

Generalize the special syntax for in-place transformation, this will allow to quickly create different editable areas inside a document with different templates / data sources.


