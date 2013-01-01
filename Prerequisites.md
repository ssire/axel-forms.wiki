To use AXEL-FORMS into a page you need first to load the AXEL library, the AXEL CSS styles and the AXEL-FORMS library. You also need to load JQuery.

## Synopsis

Put the following lines into the `<head>` section of your pages where you want to use XTiger templates :

    <!-- css -->
    <link href="path/to/axel/axel.css" rel="stylesheet" type="text/css"></link>
    <!-- js -->
    <script src="path/to/jquery/js/jquery-1.7.1.min.js">//</script>
    <script src="path/to/axel/axel.js">//</script>
    <script data-bundles-path="path/to/axel/bundles" src="path/to/axel-forms.js">//</script>

The `data-bundles-path` attribute on the `<script>` element including the `axel-forms.js` library is **mandatory**. It must points to the `bundles` folder of the AXEL distribution.

With the previous lines you can easily generate an editor with the [['template'-command|The-'template'-command]] without writing any Javascript code. The `axel-forms.js` library uses a JQuery document ready handler to install AXEL-FORMS command that it detects.

## Notes 

If you are transforming some XTiger XML templates within an iframe contained in the window where you have included AXEL and AXEL-FORMS, you also need to inject the `axel.css` stylesheets into the iframe unless the iframe content includes it.

If you are using some filters or plugins that require JQuery UI (e.g. the 'date' filter), do not forget to include it, for instance to include a custom version :

    <link href="path/to/jquery/css/ui-lightness/jquery-ui-1.8.18.custom.css" rel="stylesheet" type="text/css"></link>
    <script src="path/to/jquery/js/jquery-ui-1.8.18.custom.min.js">//</script>

If you are using the `photo` plugin from AXEL distribution, also note that you must also define an extra `finishTransmission` function and include some specific CSS rules, see the specific ['photo' plugin HOWTO](http://ssire.github.com/axel/docs/howto-photo-plugin.html).

## Minimalistic (self-transformed) editable document

    <!DOCTYPE html>

    <html lang="en" xmlns="http://www.w3.org/1999/xhtml" xmlns:xt="http://ns.inria.org/xtiger" xml:lang="en">
      <head>                  
        <!-- css -->
        <link href="{path/to/axel}/axel.css" rel="stylesheet" type="text/css"></link>
        <!-- js -->
        <script src="{path/to/3rd-part}/jquery/js/jquery-1.7.1.min.js">//</script>
        <script src="{path/to//axel}/axel.js">//</script>
        <script data-bundles-path="{path/to/axel}/bundles" src="{path/to}/axel-forms.js">//</script>
    
        <xt:head version="1.1" templateVersion="1.0" label="TestCase">
        </xt:head>
      </head>
      <body id="editor" data-template="#">
        <p><xt:use types="text" label="Test">click to edit some content</xt:use></p>
      </body>
    </html>


