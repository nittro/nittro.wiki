## AJAX

### How do I disable loading a specific link / form using AJAX?

Add `data-ajax="false"` to the link or form in question.

### How do I prevent a specific link or form from creating an entry in the browser history?

Add `data-history="false"` to the link or form in question.

### How do I track pages loaded using AJAX in Google Analytics?

Just include the usual GA tracking snippet in your layout template and Nittro will do the rest. Magic! :-)

## Transitions

### How do I add an animation to show content is being loaded?

Add the class `nittro-transition-auto` and either `nittro-transition-fade`, `nittro-transition-slide`, `nittro-transition-dim` or `nittro-transition-bar` to the element (or elements) you wish to animate.

**Pro tip:** Try adding the classes `nittro-transition-auto` and `nittro-transition-bar` to the `<body>` element.

### How do I make a different element animate for a specific link or form?

Add `data-transition="#some-other-element"` to the link or form in question.

**Note:** The only selectors supported are `#id`, `#id .class` and `.class`.

### How do I disable transition animations for a specific link or form?

Add `data-transition="false"` to the link or form in question.

## Scrolling

### How do I make Nittro scroll the top when the user navigates to a different page?

You don't. Nittro will automatically scroll up to the topmost updated snippet if not otherwise instructed.

### Okay, how do I make Nittro ignore a specific snippet when considering where to scroll to?

Add `data-scroll-ignore="true"` to any snippets you wish to ignore when scrolling up.

### How do I make Nittro always scroll to a given element?

Set the `page.scroll.target` parameter in the `bootstrap` section of your custom build configuration to a selector pointing to your desired element.

### How do I stop autoscrolling altogether?

Set the `page.scroll.target` parameter in the `bootstrap` section of your custom build configuration to `false`.

### How do I set the margin above the snippet that Nittro scrolls to?

Use the `page.scroll.margin` parameter in the `bootstrap` section of your custom build configuration.

### How to set scroll target on specific element?

Add `data-scroll-to="..."` (null | integer | selector)  attribute with requested value to any link.

## Flash messages

### How do I make flash messages work?

Render the messages in your templates using `<ul n:flashes></ul>`. Don't wrap them in snippets. Style them using the `nittro-flash` and `nittro-flash-<type>` classes.

**Note:** You need to install the Nittro macros provided by `nittro/nette-bridges` for this to work.

## Forms

### How do I make form validation work?

Render validation messages in your templates using `<ul n:formErrors></ul>` for the form's own validation errors and `<ul n:errors="field"></ul>` for the form's fields.

**Note:** You need to install the Nittro macros provided by `nittro/nette-bridges` for this to work.

### How do I prevent a form from being reset after submit?

Add `data-reset="false"` to the form in question.

## Dialogs

### How do I ask for confirmation before performing an action?

Use either the `nittro-full` pre-built package or a custom build that includes the Page and Confirm components. Add `data-prompt="Are you sure?"` and optionally `data-confirm="Yes"` and `data-cancel="No"` to the link or form that should ask the user's blessing before being loaded. Style using the `nittro-dialog`, `nittro-dialog-confirm`, `nittro-dialog-content`, `nittro-dialog-buttons`, `nittro-dialog-button` and `nittro-dialog-button-text` classes.

### How do I display a snippet loaded by a specific link or form in a modal dialog?

Use either the `nittro-full` pre-built package or a custom build that includes the Page and Dialogs components. Add `n:dialog="<name>:<snippet>"` to the link or form in question. In the template that renders the content you want to display in a dialog add `data-action="cancel"` to any links or buttons that should close the dialog _instead_ of being loaded. (Links and buttons within the dialog that _don't_ have `data-action="cancel"` will close the dialog _in addition_ to being loaded.)

**Note:** You need to install the Nittro macros provided by `nittro/nette-bridges` for this to work.