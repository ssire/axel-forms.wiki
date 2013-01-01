AXEL-FORMS extends [AXEL](https://github.com/ssire/axel/wiki) with form-oriented plugins and with two new modules :

* $axel.binding : binding classes to set dynamic authoring constraints on documents
* $axel.command : command classes to easily create command buttons (e.g. "Save") to create editors

AXEL and AXEL-FORMS together allow to create form-based applications. It offers an alternative to XForms.

## AXEL-FORMS Roadmap

* 'list' plugin compatible with 'prefill' and 'autocomplete' filters (that seems to be redundant with the improved 'select' plugin in 1.3.y)
* [['import' binding|Transclusion]] to retrieve record data associated with a key from a database and fill some target group of fields with that data (e.g. selecting a contact person and filling its first name, last name and company)

### Current planning ([[latest version|http://ssire.github.com/axel-forms]] number in bold)

To be done

## AXEL-FORMS components overview

### Primitive editors (`types="plugin"`)

* 'choice' : native HTML select / option field for forms
* 'input' : native HTML input field for forms (input, checkbox, radio button)

### Bindings (`data-binding="name"`) 

* [['interval'|The-'interval'-binding]] : constrain two dates to follow each other
* [['conditional'|The-'conditional'-binding]] : hide / show fields depending on other fields values
* [['unique'|Unique-Binding]] : uniqueness constraint
* [['regexp'|Regexp-Binding]] : regexp validation 
* [['blacklist'|Blacklist-Binding]] : excludes some values from input value space

### Commands (`data-command="name"`)

* [['template'|The-'template'-command]] : in-place loading and transformation of an XTiger XML template (to create an editor)
* [['submit'|The-'submit'-command]] : classical form submission with an editor's content
* [['save'|The-'save'-command]] : create a button to save an editor's content to a server with XHR
* [['dump'|The-'dump'-command]] : create a button to dump an editor's content (to XML)
* [['reset'|The-'reset'-command]] : create a button to reset an editor's content to start editing a new document
* [['preview'|The-'preview'-command]] : create a button to preview an editor's content
* [['transform'|The-'transform'-command]] : applies an XSLT transformation to the editor's content and show the result to the user


