The `nittro/nette-bridges` Composer package provides a DI Extension which will automatically register a number of useful Latte macros, as well as a couple of Traits and a base Presenter class that you can use to simplify backend development.

## Installation
Get the package:
 - **Nette 2.4 stable**:
   ```bash
   composer require nittro/nette-bridges
   ```
 - **Nette 3.0 alpha and up** (needs `minimum-stability: dev` in `composer.json`):
   ```bash
   composer require nittro/nette-bridges:^2.1
   ```

Next, add `Nittro\Bridges\NittroDI\NittroExtension` to the `extensions` section in your application config file.

### Configuration

If you find that Nittro defines some macros that conflict with your own custom macros or with macros from a third party, you can enable the "no-conflict" mode in your application config:

```neon
nittro:
    noconflict: true
```

All Nittro macros will then be available only with the `ntr.` prefix.

## Latte macros

### `{snippet.id <name>}`
Outputs the HTML ID of the snippet `<name>` of the current component.

### `{param <name>}`
Outputs the full name of parameter `<name>` of the current component. Useful when you need to construct an URL on the client side.

### `{flashes[ <tag=div>]}`, `n:flashes` (no arguments)
Renders flash messages of the current component in a manner that enables the Nittro Flashes component to render flashes received in payload. Use `n:flashes` along with `data-flash-rich="true"` to enable HTML in flash messages. Additional HTML classes to apply to flash messages can be applied using `data-flash-classes="class1, class2-%type%"`.

### `n:flashes.target[="<placement>"]`
Marks the element as the *flash target* for the current component. This means that any flashes of the current component received in a response payload will be rendered as floating bubbles similar to Twitter Bootstrap's Tooltips. Preferred placement of the flashes relative to the element can be specified using the `top`, `bottom`, `left` or `right` keyword.

### `n:dynamic="<id mask>"`
Marks the element as a dynamic snippet container. If the element already has a `class` attribute, it must contain the `nittro-snippet-container` class; otherwise it's added automatically. The `<id mask>` parameter should be a regular expression that matches the HTML IDs of the dynamic snippets; e.g.:

```latte
<ul n:snippet="list" n:dynamic="item-\d+">
    {foreach $items as $id => $label}
        <li n:snippet="item-$id">{$label}</li>
    {/foreach}
</ul>
```

### `{errors <input name>}`, `n:errors="<input name>"`
Renders server-side validation errors of the specified form element in a manner which will allow client-side validation errors to be rendered the same way. To render errors of a composite input (such as a radio list) use the same syntax as with the `n:name` or `{input}` macros - `{errors myInput:}` or `{errors myInput:myOption1}`. To render errors outside the form element prefix the input name with the form name followed by a dash (`-`), same as you would when calling `getComponent()` to access the input from the form's container.

### `{errors.form[ <form name>]}`, `n:errors.form[="<form name>"]`
Renders the form's *own* validation errors in a manner which will enable client-side validation errors to be rendered the same way. To render errors outside the form element provide the `<form name>` parameter.

### `{input.id <input name>}`
Outputs the HTML ID of the specified form input. Same rules for `<input name>` apply as for the `{errors}` macro: composite inputs may be addressed using the usual colon-separated notation and outside the form itself the input name should be prefixed with the form name followed by a dash.

### `{form.id[ <form name>]}`
Outputs the HTML ID of the specified form. To use outside the form itself provide the `<form name>` parameter.

### `n:dialog="..."`, `n:dialog.form="..."`, `n:dialog.iframe="..."`
Use on links and forms to display content using a Nittro Dialog. The `n:dialog.form` macro enhances the behaviour of dialogs which contain forms; the `n:dialog.iframe` macro loads the referenced content in an iframe instead of inline in the current document. The arguments to this macro are formally:
```
[ <ref @self|@current>:keep, ] <name>[:<source>] [, <option1 => value1, option2 => value2, ...>]
```
 - By default Nittro will close the topmost open dialog when a new page transaction starts. `<ref>:keep` can be used to prevent this behaviour and keep the dialog open; the difference between `@self` and `@current` is that `@self` will only be applied if the element you're using this macro on is rendered *within* the topmost open dialog at the time Nittro would close it, whereas `@current` will apply to the topmost open dialog regardless of its relation to the element with `n:dialog`.
 - `<name>` is the name of the dialog; this can be used to reference the dialog from the backend in order to close it or update it with new content. Dialog names should be unique; Nittro therefore prefixes the supplied `<name>` similarly to how Nette prefixes snippet IDs, only the root prefix is `dlg-` instead of `snippet-`. You can prefix the supplied name with `@` to keep it unprefixed.
 - `<source>` is the name of the snippet which should be rendered within the dialog. Only useful for `n:dialog` and `n:dialog.form`; the `n:dialog.iframe` macro takes the iframe URL from the `href` or `action` attribute of the link or form on which it is applied. If the `<source>` parameter is not present in a `n:dialog` or `n:dialog.form`, it's assumed to be the same value as `<name>` (obviously prefixed the way snippet IDs usually are).
 - `<options>` are further options that you wish to pass on to the dialog factory; the most useful of these is `classes`, which will add the supplied classes to the root element of the dialog.

## Presenter and Component traits

### `Nittro\Bridges\NittroUI\PresenterUtils` Trait
tbc

### `Nittro\Bridges\NittroUI\ComponentUtils` Trait
tbc