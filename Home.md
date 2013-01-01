AXEL-FORMS is a set of Javascript extensions to [AXEL](https://github.com/ssire/axel/wiki). It defines plugins to create form controls, a binding mechanism to set dynamical authoring constraints and a command mechanism to quickly embed editors into web pages. The former two are defined within the following modules :

* $axel.binding : binding classes to set dynamic authoring constraints on documents
* $axel.command : command classes to easily create command buttons (e.g. "Save") to create editors

AXEL and AXEL-FORMS together allow to create _form-based_ user interfaces. They offer an alternative to XForms.

## AXEL-FORMS Roadmap

### Current planning ([[latest version|http://ssire.github.com/axel-forms/]] number in bold)

* **0.1** : initial public preview

### To be planned

* rename 'condition' binding into 'switch' binding 
* rename _name_ parameter of 'input' plugin into _set_
* 'list' plugin compatible with 'prefill' and 'autocomplete' filters (redundant with improved 'select' plugin in AXEL 1.3.y ?)
* [['import' binding|Transclusion]] to retrieve record data associated with a key from a database and fill some target group of fields with that data (e.g. selecting a contact person and filling its first name, last name and company)

## AXEL-FORMS components overview

### Primitive editors (`types="plugin"`)

* 'choice' : native HTML select / option field for forms
* [['input' binding|The-'input'-plugin]] : native HTML input field for forms (input, checkbox, radio button)

### Bindings (`data-binding="name"`) 

**Synopsis** 

    <host-element data-binding="name" data-variable="name" data-_parameter_="value">
      ...some template fragment---
    <host-element>
    
Try the [demonstration editor](http://ssire.github.com/axel-forms/editor/editor.xhtml) to test these bindings and get some examples of use :

* [['interval'|The-'interval'-binding]] : constrain two dates to follow each other
* [['conditional'|The-'conditional'-binding]] : hide / show fields depending on other fields values
* [['unique'|Unique-Binding]] : uniqueness constraint
* [['regexp'|Regexp-Binding]] : regexp validation 
* [['blacklist'|Blacklist-Binding]] : excludes some values from input value space

### Commands (`data-command="name"`)

**Synopsis** 

    <div id="editor" data-template="_some template url_">
    </div>
    ...
    <button data-command="name" data-target="editor" data-_parameter_="value">Name</button>
    
Try the [demonstration editor](http://ssire.github.com/axel-forms/editor/editor.xhtml) to test these commands and get some examples of use :

* [['save'|The-'save'-command]] : create a button to save an editor's content to a server with XHR
* [['submit'|The-'submit'-command]] : classical form submission with an editor's content
* [['reset'|The-'reset'-command]] : create a button to reset an editor's content to start editing a new document
* [['preview'|The-'preview'-command]] : create a button to preview an editor's content
* [['dump'|The-'dump'-command]] : create a button to dump an editor's content (to XML)
* [['transform'|The-'transform'-command]] : applies an XSLT transformation to the editor's content and show the result to the user
* [['template'|The-'template'-command]] : in-place loading and transformation of an XTiger XML template (to create an editor)


