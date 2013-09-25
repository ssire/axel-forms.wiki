Synopsis
--------

Generic use :

    <button data-command="save" data-target="editor" [data-src="url"]>Save</button>

The 'save' command serializes the XML data contained inside an editor and submit it with an AJAX POST method call to a server using an `"application/xml; charset=UTF-8"` content type. The `save` command triggers itself on 'click' events on its host element. 

The `data-target` attribute is the identifier of an editor generated with the ['transform' command](The%20'transform'%20command).

Serialized data is sent to the URL pointed to by the `data-src` attribute of the target editor if present, or by the optional `data-src` attribute of the host element otherwise (e.g. `button`).

Note
----

The 'save' command is to AXEL-FORMS what the [XForms submission element](http://www.w3.org/TR/xforms/#submit) is to XForms.

AJAX protocol
------

When the server returns a response with a `201` status code and a 'Location' HTTP header, the `save` command does a Javascript redirection (i.e. it replaces the window location href) to that location.

Whe the server returns a 201 and no location header, the `save` command uses an extra `data-replace-target` attribute to give feedback (see below "Alternative feedback").

When the server returns a 409 status code (Conflict) and a 'Location' HTTP header, the `save` command does a Javascript redirection (i.e. it replaces the window location href) to that location. 

In all the other cases (e.g. 500 internal error, 400, 401, 404, etc.), the 'save' command expects the XHR responseXML to contain an error message of the form : 

    <error>
       <message>message to display</message>
    </error>

It displays the _message to display_  using the $axel.command.logError function (default implementation calls `alert`).

Alternative feedback
----

**Synopsis** :

    <button data-command="save" data-target="editor" [data-src="url"]
      data-replace-target="identifier" data-replace-type="swap|all">Save</button>

The `data-replace-target`  must point to a target element with the same identifier in the window. An optional `data-replace-type` attribute can specify two ways to display the XHR responseText :

- when `data-replace-type="all"` (which is the default if the attribute is missing), the XHR responseText will be copied in place of the target element

- when `data-replace-type="swap"`, the XHR responseText will be inserted after the target element and made visible, while the target element will be hidden

The second case can be used to display a feedback message containing a button with a `continue` command to resume editing.

Optional `data-transaction` attribute
----

To be documented

Server-side reception of submitted data
----

The 'save' command uses an AJAX call to send the data serialized from the editor to the server, if you prefer traditional HTML form submission you may prefer to use the `submit` command. Basically it does :

    $.ajax({
      url : url,
      type : method,
      data : data,
      dataType : 'xml',
      cache : false,
      timeout : 10000,
      contentType : "application/xml; charset=UTF-8",
      success : $.proxy(saveSuccessCb, this),
      error : $.proxy(saveErrorCb, this)
      });

Reading the data depends of your server-side development framework.

For eXist-DB you can read the data with:

    request:get-data()


