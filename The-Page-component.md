The Page component is what binds all of Nittro's awesomeness together and what applies said awesomeness to your page. It dispatches links and forms with the `ajax` class through the `ajax` service, manages snippets and browser history, displays flash messages when they are received and generally rocks. Let's take a more detailed look at all the stuff it does:

### AJAX
All links (and forms, if the Forms component is also installed) with the HTML class `ajax` are, when clicked / submitted, dispatched through the `ajax` service. Forms support AJAX file uploads. You can also navigate manually, using one of the following three methods:

#### Page.open(url[, method[, data[, context]]])
Loads the specified URL using AJAX; the default method is GET. Processes the result as if the AJAX request was triggered by clicking a link or submitting a form. This is useful if you want to manually load a page from within a script. The only non-obvious parameter is `context`, this can be used to control transition effects, enable or disable saving the loaded page to the browser history and more. Returns a Promise.

#### Page.openLink(link[, evt])
Opens a HTML link's href as if it were clicked. If the optional `evt` argument is passed along with the link element, its `preventDefault()` method is called when the request is dispatched. Returns a Promise.

#### Page.sendForm(form[, evt])
Just like Page.openLink(), except for forms. Only available if the Forms component is also installed. If the request succeeds, the form is reset. Returns a Promise.



### Snippet lifecycle
A snippet can be in the page forever, like the site navigation menu, or it can barely flicker into existence, only to be erased again from all memory by the impatient user. The Page service provides a simple workflow to manage your snippets' short and unhappy lives.

When certain snippets appear on a page, they may need additional scripts to be run, for example to bind event listeners or prepare dialog boxes etc. When snippets are about to leave a page or get overwritten by new content they may also need to execute some code, for example to clean up event listeners or dialog boxes. That gives us a _setup_ phase and a _teardown_ phase.

Each time a script modifies the DOM in some way the browser marks everything affected by the change as invalid; later, when the script is done executing and the browser is free to do its magic, it looks back at everything that's been marked as invalid and proceeds to apply the changes - this may or may not include recomputing parts of (or all of!) the page's layout, the CSS rules applied to each element and more. But imagine that a script attempts to _read_ a property of the DOM while a part of the DOM is invalid - how should the browser proceed to make sure it returns the correct value? Well, it doesn't really have a choice - it must put all current script execution on hold, recompute the changes and then get back to the script with the appropriate value. This means that even the simplest of things like `var width = myElement.offsetWidth;` can mean a non-obvious amount of work for the browser. Now imagine there's a number of mostly independent components being rendered at the same time and that all of them might do a lot of read / write operations on the DOM to get their respective jobs done. If not implemented properly, this could lead to _layout trashing_ - a _very_ noticeable slowdown in page render time (mostly noticeable because in extreme cases it can cause the browser to actually _freeze_ for periods of time - my personal record was close to a full minute!!).

This is why we want to perform all DOM operations in a batch: first all the read operations, like measuring an element's dimensions or position, because the read operations don't invalidate anything, and then all the write operations. If at all possible, we'd also like to do this application-wide, not per-component.

That brings us to the four phases of a snippet's lifecycle:
 - *PREPARE_SETUP*, where you can read the DOM all you like, but mustn't write to it;
 - *RUN_SETUP*, where you should only write to the DOM, never read from it;
 - *PREPARE_TEARDOWN*, where you again shouldn't make any changes to the DOM; and
 - *RUN_TEARDOWN*, where you can smash the DOM to pieces for all I care.

The `Page.getSnippet(id)` method will return a `Nittro.Page.Snippet` instance which has two methods you can use to register scripts to run during the individual lifecycle phases: `Snippet.setup([prepare, ]run)` and `Snippet.teardown([prepare, ]run)`. The `prepare` callbacks are optional in both cases: if only one argument is specified, it is run in the corresponding `run` phase. Both methods return the original `Snippet` instance, allowing chaining. So for example:

```js
var width = null;

di.getService('page').getSnippet('snippet--content')
    .setup(
        function(elem) {
            // 'elem' is the snippet's DOM element
            width = elem.offsetWidth;
        },
        function(elem) {
            elem.textContent = 'This snippet is ' + width + ' pixels wide.';
        }
    )
    .teardown(
        function() {
            // cleanup
            width = null;
        }
    );
```


### Dynamic snippets
Nittro has advanced support for dynamic snippets. Not only can dynamic snippets be added and / or removed to a container, but they can also be sorted using complex sorting criteria.

All dynamic snippet containers at a bare minimum need to have the `nittro-snippet-container` class and the `data-dynamic-mask` attribute. The dynamic mask is a regexp which should match the dynamic snippet IDs. Example:
```html
<ul n:snippet="list" class="nittro-snippet-container" data-dynamic-mask="snippet--item-\d+">
    {foreach $items as $item}
        <li n:snippet="item-$item->id">{$item->name}</li>
    {/foreach}
</ul>
```

If you use the Nittro Latte macros from the `nittro/nette-bridges` composer package, you can simplify that to:
```html
<ul n:snippet="list" n:dynamic="item-\d+">
    ...
```

More fine-grained control over dynamic snippets is possible using the `data-dynamic-element` and `data-dynamic-sort` attributes. The `data-dynamic-element` attribute specifies what HTML element should the dynamic snippets be, the default being `div`. You can also specify classes that should be added to newly inserted dynamic snippets by appending the classes to the element, separated by dots, for example `data-dynamic-element="li.class1.class2"`. The `data-dynamic-sort` attribute controls _where_ new dynamic snippets would appear in a container. The default value is `append`, which has quite an obvious meaning; you can also specify the similarly reasonable value of `prepend`, or a much less comprehensible (but also a lot more powerful) _sort directive_.

#### Sorted dynamic snippets
When appending or prepending new dynamic snippets isn't gonna cut it in your app, you can specify advanced sorting criteria for a dynamic snippet container. To do that, set the value of the `data-dynamic-sort` attribute of the container to one or more sorting rules, separated by a comma. A sorting rule consists of a simple selector (in this case you are limited to a single class selector like `.class1`), followed optionally by either an attribute name enclosed in square braces or a dataset field name enclosed in normal parentheses, followed optionally by a space and a directionality keyword (`asc` or `desc`). A couple of examples:

```
// Sort by the text content of the first element
// with the 'surname' class in ascending order,
// then by the 'value' attribute of the first element
// with the 'name' class
data-dynamic-sort=".surname asc, .name[value] asc"

// Sort by the 'data-timestamp' attribute of the first
// element with the 'event-date' class in descending order.
// Except not really by the *attribute*, but by the corresponding
// dataset field, which has the advantage of being a parsed
// value - especially handy for sorting by numeric values
data-dynamic-sort=".event-date(timestamp) desc"
```

#### Removing dynamic snippets
If you need to remove a dynamic snippet when a link is clicked or a form is submitted, you can use the `data-dynamic-remove` attribute on the link. The value should be one or more simple selectors, separated by a comma; "simple" means that you can use either an `#id` selector, a `.class` selector, or a `#id .class` (but not more complex stuff like more than one class or multiple levels, adjacency selectors etc.). Here's an example featuring the `snippetId` macro from `nittro/nette-bridges`:
```html
<li n:snippet="item-$item->id">
   {$item->name}
   <a href="remove! $item->id" data-dynamic-remove="#{snippetId item-$item->id}">
          Remove
   </a>
</li>
```

### Page transitions
Because loading a page in the background using AJAX looks like nothing's happening to the user, it is a good practice to apply brief animations, or transitions, to the most important parts of the page that are going to be updated. Nittro gives you the tools to do this easily and consistently and, most importantly, in the part of your code where presentation matters belong: the stylesheets. Nittro doesn't animate the transitioned elements directly in any way; instead, it just applies a given set of classes in a given order and it is up to you to specify the animations as CSS transitions in your stylesheet. This gives you all the flexibility of CSS while also being considerate of the user experience: CSS transitions are predictable for the browser and therefore the browser can employ optimisation techniques such as hardware acceleration etc. Check out the file `src/css/nittro-transitions.less` to see a couple of very basic transition implementations to give you some ideas :-)

To specify which elements should transition when a link is clicked or a form is submitted you can use the `data-transition` attribute. Its value should be one or more comma-separated simple selectors targeting the elements you'd like to transition. "Simple selector", as previously, means that the selector can only be a single ID or class selector or `#id .class` - so you can only use things like `#snippet--content` or `#list .item`, not advanced stuff like `#snippet-content > div + section.content`. By default, if no `data-transition` attribute is present on the link or form being processed, Nittro looks for any elements with the `nittro-transition-auto` class and applies transitions to these.

The three phases of navigating from page to page are as follows:
 - **The `out` phase**: The AJAX request is sent and the classes `nittro-transition-out` and `nittro-transition-active` are added to all the transitioning elements
 - **The `middle` phase**: When all transitioning elements have finished their transitions or when the AJAX request finishes loading, whichever comes later
     - The `nittro-transition-out` and `nittro-transition-active` classes are removed from the transitioning elements and replaced with `nittro-transition-middle`
     - The *PREPARE_TEARDOWN* and *RUN_TEARDOWN* phases are run for any snippets which are about to be removed from the page or updated with new content
     - The `before-update` event is fired on the Snippet manager service
     - Any snippets received in the AJAX response are applied to the page
     - The *PREPARE_SETUP* and *RUN_SETUP* phases of the snippets' lifecycle are run
     - The `after-update` event is fired on the Snippet manager service
 - **The `in` phase**: The `nittro-transition-middle` class is removed from the transitioning elements and replaced with `nittro-transition-active` and `nittro-transition-in`. After the transitioning elements finish transitioning the `nittro-transition-active` and `nittro-transition-in` classes are removed again.