AXEL-FORMS support for transclusion (live or dead copy).

## The 'autofill' filter

Each time the user changes the current selection in a 'choice' input field, the filter will load an XML content from an URL built with the current selection value (variable `$_`) and load that content into the target section of the document matching the CSS selector given in the `autofill_target` parameter. The CSS selector is applied to the whole document.

**Synopsis** 

    <xt:use types="choice" values="{values}" i18n="{i18n}" label="{some}"
          param="filter=autofill;autofill_url=/complete/$_;autofill_target=#target"
    ></xt:use>
    <div id="target">...editor section to be completed...</div>


