AXEL-FORMS is a set of Javascript extensions to [AXEL](https://github.com/ssire/axel/wiki). It defines plugins to create form controls, a binding mechanism to set dynamical authoring constraints and a command mechanism to quickly embed editors into web pages. The former two are defined within the following modules :

* $axel.binding : binding classes to set dynamic authoring constraints on documents
* $axel.command : command classes to easily create editors with command buttons (e.g. "Save")

Read the [[prerequisites|Prerequisites]] page to learn how to include AXEL and AXEL-FORMS into a page.

AXEL and AXEL-FORMS together allow to create _form-based_ user interfaces. They offer an alternative to XForms.

## AXEL-FORMS Roadmap

### Current planning ([[latest version|http://ssire.github.com/axel-forms/]] number in bold)

* **0.1** : initial public preview
* **0.2** : finalize `$axel.command` and `$axel.binding` APIs and compatibility with `$axel` wrapped set 
* ? : integration with AXEL (to maintain a single project)
* create documentation templates for all bindings / commands

### Proposals

* support for multiple editors on the same page
  * through multiple `data-template="url"` or `data-template="#"` instructions for editors created after page rendering
  * with a new `data-command="edit"` command to create an _edit_ button, its `data-edit-target` referring to a _data-template_ that would be delayed until the button is clicked (issue: how and where to display local Save / Cancel / Preview commands ?)
* rename 'condition' binding into 'switch' binding 
* rename _name_ parameter of 'input' plugin into _set_
* 'list' plugin compatible with 'prefill' and 'autocomplete' filters (redundant with improved 'select' plugin in AXEL 1.3.y ?)
* [['import' binding|Transclusion]] to retrieve record data associated with a key from a database and fill some target group of fields with that data (e.g. selecting a contact person and filling its first name, last name and company)
* 'transform' command : applies an XSLT transformation to the editor's content and show the result to the user 
* `data-binding="sum"` to dynamically display a sum of several fields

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

Bindings with a side effect : 

* 'conditional' : hide / show fields depending on other fields values
* 'clear' : unselect a group of checkboxes (compatible with 'input' plugin)
* 'select' : select a group of checkboxes (compatible with 'input' plugin)

Bindings for validation :

* 'interval' : constrain two dates to follow each other
* 'blacklist' : excludes some values from input value space
* 'regexp' : regexp validation 
* 'unique' : uniqueness constraint
* 'required' : check that at least one radio button or one checkbox is selected in a group (compatible with 'input' plugin)

### Commands (`data-command="name"`)

**Synopsis** 

    <div id="editor" data-command="transform" data-template="{some template url}"></div>
    ...
    <button data-command="{name}" data-target="{editor}" data-{parameter}="value">Name</button>
    
Try the [demonstration editor](http://ssire.github.com/axel-forms/editor/editor.xhtml) to test these commands and get some examples of use.

Commands that create an editor :

* [['transform'|The-'transform'-command]] : in-place loading and transformation of an XTiger XML template (to create an editor)

Commands that apply to an editor : 

*  [['save'|The-'save'-command]] : create a button to save an editor's content to a server with XHR
* 'submit' : classical form submission with an editor's content
* validate' : create a button to validate an editor's content (in conjunction with the use of bindings for validation)
* 'reset' : create a button to reset an editor's content to start editing a new document
* 'dump' : create a button to dump an editor's content (to XML)

Other commands :

* 'preview' : create a button to preview an editor's content