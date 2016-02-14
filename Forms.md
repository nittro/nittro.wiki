Nittro makes use of the Nette/Forms distribution asset netteForms.js to provide form validation, extending that functionality with form data serialization mechanisms and a couple of other nifty goodies.

### Nittro.Forms.Locator
Since there only should be at most one instance of the Nittro.Forms.Form class for a given HTML form element, the recommended way of getting an instance of this class is using the Nittro.Forms.Locator service. In the example bootstrap file this service is registered in the DIC as 'formLocator', so if you use that, the way to get a Nittro.Forms.Form instance for a given HTML form would be something like:

```js
_context.invoke(function(di) {
    // The argument to the getForm() method can either be
    // the form's HTML id or the actual DOM element
    var frm = di.getService('formLocator').getForm('frm-myForm');

});
```

If you use the distribution bootstrap and the Page service as well, form instances are automatically removed from the Locator service as soon as the corresponding HTML form elements disappear from the page. You can remove a Form class instance manually using the removeForm() method which also accepts either the HTML id or the actual DOM element.

The Locator service additionally overrides the default error handling from netteForms.js. When a validation fails, netteForms.js would show you an alert box and put focus in the failing form input. The Locator service triggers an 'error' event on the corresponding Nittro.Forms.Form instance instead. The default behaviour the Locator service registers for error events on Nittro.Forms.Form instances is to show a flash message located near the failing form input. You can listen for errors using the Nittro.Forms.Form.on(event, handler) method and you can prevent the default behaviour much as you would any other JavaScript event by using the preventDefault() method of the passed event object.

### Nittro.Forms.Form
The Nittro.Forms.Form class wraps most of the basic functionality for interacting with forms. There is currently no support for input type="image" elements, but apart from that, all standard functionality should be there. The class has the following methods:

#### Form.getElement([name])
Returns the form element if no name argument is specified, or the form input with the given name if a name is, indeed, given.

#### Form.setSubmittedBy(value)
Sets the 'nette-submittedBy' value. Note that most of the times you don't need to worry about this because upon clicking a submit button the Form class sets this automatically.

#### Form.validate()
Runs the netteForms.js validations for this form. If a validation fails, returns false. If no errors are found, it triggers the 'validate' event on the Form instance which allows you to add your own custom validations. If the event's default behaviour isn't prevented, returns true, otherwise returns false.

#### Form.setValues(values[, reset])
Sets the form's values. If the 'reset' argument is omitted or falsy, only fields whose values are explicitly specified in the 'values' argument are set; if 'reset' is set to a truthy value, fields whose values aren't specified in the 'values' argument are reset to an empty value unless they have the 'no-reset' class.

#### Form.setValue(name, value)
Sets the value of a single field. Value can be an array for multi-select and multi-checkbox fields. File inputs can only be reset to empty using this method; the field's parent node's inner HTML is replaced with itself to achieve this as the file input's value property is readonly.

#### Form.serialize()
Serializes the form's data into a Nittro.Ajax.FormData object. Triggers a 'serialize' event on the Form instance which allows you to append arbitrary data to the returned value: the created Nittro.Ajax.FormData object is passed to the event handlers as the 'data' property of the passed event object.

#### Form.submit([by])
Submits the form, either by triggering a HTML 'click' event on the submit button specified by the 'by' argument, or by triggering a DOM 'submit' event on the HTML form element itself. The Form class by default listens to 'submit' events on the HTML form element and reacts by triggering a 'submit' event on the Form instance; preventing the default action of the Form instance's 'submit' event will prevent the default action of the native DOM 'submit' event which in turn will prevent the form from submitting. If the Form instance's 'submit' event's default action isn't prevented, the Form.validate() method is called next; if it returns false, the native DOM 'submit' event's default action is again prevented.

#### Form.reset()
Triggers the DOM 'reset' event on the form element. The Form class by default listens for the 'reset' events and when they occur, it attempts to reset the more wilful input elements like checkboxes and select boxes; you can specify a 'data-default-value' attribute to tell the Form class what the default state of these elements should look like, or you can give them the 'no-reset' class to prevent this behaviour.

### A note about netteForms.js

The distribution `netteForms.js` asset has one very annoying feature: if you load it in a browser environment, it automatically registers handlers for any forms which are present on the page when it first loads. This behaviour is incompatible with Nittro. Therefore you need to edit your copy of `netteForms.js` and remove or comment out the following line in the initialisation section:

```js
global.Nette.initOnLoad();
```

If you use the full distribution package of Nittro (`nittro.full.js`), it already contains a patched version of `netteForms.js`, so you don't need to worry about this.
