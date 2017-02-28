If you use one of the prebuilt packages or if you include the Forms component in a custom build, Nittro automatically validates forms using `netteForms.js` according to rules you specified in your form factory. On top of the validators built into `netteForms.js` Nittro adds client-side support for `Form::MIME_TYPE`, but beware that MIME type detection in the browser can suck even more than on the server - it is only recommended that you use it for very common file types like images, PDFs etc.

### Rendering validation errors

The user experience when an error occurs during client-side validation should be as close as possible to the user experience when validation fails on the server. Nittro tries quite hard to help with this: if you use the default Nette form renderer, validation errors will be rendered as `<span>` elements with the class `error` next to the form field that the error pertains to. If you render your forms manually you can make use of the Latte macros that ship with the `nittro/nette-bridges` Composer package:

* `n:errors="example"` - This macro will render any errors associated with the field `example`. If the element the macro is applied to is a HTML list, the errors will be rendered as `<li>` elements; otherwise they will be rendered as `<p>` elements. Note that the macro will take care of rendering server-side validation errors for you, but on top of that, it will give the container element an HTML ID that Nittro can then use to render client-side errors.
* `n:formErrors` - This macro will render errors associated with the form itself. Other than that it works the same as the `n:errors` macro, except you don't need to pass the form's name.

### Live validation

By default validation takes place when the whole form is submitted. By setting the `data-validation-mode="live"` attribute on an input field you can cause that field's validation to trigger on its `blur` event, i.e. anytime the user leaves the field. You can also set `data-validation-mode="live"` on the form element itself to enable live validation for all the form's fields (but you can still override this for specific fields by adding `data-validation-mode="default"` to them).