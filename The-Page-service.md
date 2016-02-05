The Page service is what binds all of NetteJS's awesomeness together and what applies that awesomeness to your page. It dispatches links and forms with the 'ajax' class through the 'ajax' service, manages snippets and browser history, displays flash messages when they are received and generally rocks. Let's take a more detailed look at all the stuff it does:

### AJAX
All links and forms with the HTML class 'ajax' are, when clicked / submitted, dispatched through the 'ajax' service. Forms support AJAX file uploads. You can also navigate manually, using one of the following three methods:

#### Page.open(url[, method[, data]])
Loads the specified URL using AJAX; the default method is GET. Processes the result as if the AJAX request was triggered by clicking a link or submitting a form. This is useful if you want to manually load a page from within a script. Returns a Promise.

#### Page.openLink(link[, evt])
Opens a HTML link's href as if it were clicked. If the optional 'evt' argument is passed along with the link element, its preventDefault() method is called when the request is dispatched. Returns a Promise.

#### Page.sendForm(form[, evt])
Just like Page.openLink(), except for forms. If the request succeeds, the form is reset. Returns a Promise.



### Snippet lifecycle
A snippet can be in the page forever, like the site navigation menu, or it can barely flicker into existence, only to be erased again from all memory by the impatient user. The Page service provides a simple workflow to manage your snippets' short and unhappy lives.

When certain snippets appear on a page, they may need additional scripts to be run, for example to bind event listeners or prepare dialog boxes etc. When snippets are about to leave a page or get overwritten by new content they may also need to execute some code, for example to clean up said event listeners and dialog boxes. That gives us a "setup" phase and a "teardown" phase.

But if many snippets need to do extensive damage to the DOM in their setup and teardown scripts, parts of the DOM, the layout or the active CSS rules may become "invalidated" and as they are accessed from the scripts again the browser is forced to stop the scripts and recompute the invalidated parts. This is why we want to perform all DOM operations in a batch: first all the read operations, like measuring an element's dimensions or position, because the read operations don't invalidate anything, and then all the write operations. That brings us to the four phases of a snippet's lifecycle:
 - *PREPARE_SETUP*, where you can read the DOM all you like, but shouldn't write to it;
 - *RUN_SETUP*, where you should only write to the DOM, never read from it;
 - *PREPARE_TEARDOWN*, where you again shouldn't make any changes to the DOM; and
 - *RUN_TEARDOWN*, where you can smash the DOM to pieces for all I care.

The Page.getSnippet(id) method will return a Nette.Page.Snippet object which has two methods you can use to register scripts to run during the individual lifecycle phases: Snippet.setup([prepare, ]run) and Snippet.teardown([prepare, ]run). The 'prepare' callbacks are optional in both cases: if only one argument is specified, it is run in the corresponding 'run' phase. Both methods return the original Snippet instance, allowing chaining. So for example:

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
NetteJS has advanced support for dynamic snippets. Not only can dynamic snippets be added and / or removed to a container, but they can also be sorted using complex sorting criteria.

All dynamic snippet containers at a bare minimum need to have the 'snippet-container' class and the 'data-dynamic-mask' attribute. The dynamic mask is a regexp which should match the dynamic snippet ids. Example:
```html
<ul n:snippet="list" class="snippet-container" data-dynamic-mask="snippet--item-\d+">
    {foreach $items as $item}
    <li n:snippet="item-$item->id">{$item->name}</li>
    {/foreach}
</ul>
```

More fine-grained control over dynamic snippets is possible using the 'data-dynamic-element' and 'data-dynamic-insert-mode' attributes. The 'data-dynamic-element' attribute specifies what HTML element should the dynamic snippets be, the default being DIV. You can also specify classes that should be added to newly inserted dynamic snippets by appending the classes to the element, separated by dots, for example `data-dynamic-element="li.class1.class2"`. The 'data-dynamic-insert-mode' attribute controls *where* new dynamic snippets would appear in a container. The default value is 'append', which has quite an obvious meaning; you can also specify the similarly reasonable value of 'prepend', or a much less comprehensible (but also a lot more powerful) sort directive.

#### Sorted dynamic snippets
When appending or prepending new dynamic snippets isn't gonna cut it in your app, you can use the 'sorted' insert mode for a dynamic snippet container. To do that, set the value of the 'data-dynamic-insert-mode' attribute of the container to 'sorted:', followed by one or more sorting rules, separated by a semicolon. A sorting rule consists of a simple selector (in this case you are limited to a single class selector like '.class1'), followed optionally by either an attribute name enclosed in square braces or a dataset field name enclosed in '<' and '>', followed optionally by a space and a directionality keyword ('asc' or 'desc'). A couple of examples:

```
// Sort by the text content of the first element
// with the 'surname' class in ascending order,
// then by the 'value' attribute of the first element
// with the 'name' class
data-dynamic-insert-mode="sorted: .surname asc, .name[value] asc"

// Sort by the 'data-timestamp' attribute of the first
// element with the 'event-date' class in descending order.
// Except not really by the *attribute*, but by the corresponding
// dataset field, which has the advantage of being a parsed
// value - especially handy for sorting by numeric values
data-dynamic-insert-mode="sorted: .event-date<timestamp> desc"
```

#### Removing dynamic snippets
If you need to remove a dynamic snippet when a link is clicked or a form is submitted, you can put the dynamic snippet's ID in the link or form's 'data-dynamic-remove' attribute:

```html
<li n:snippet="item-$item->id">
   {$item->name}
   <a href="remove! $item->id" class="ajax"
      data-dynamic-remove="{$control->getSnippetId('item-' . $item->id)}">
          Remove
   </a>
</li>
```

### Page transitions
Because loading a page in the background using AJAX looks like nothing's happening to the user, it is a good practice to apply brief animations, or transitions, to the most important parts of the page that are going to be updated. NetteJS gives you the tools to do this easily and consistently and, most importantly, in the part of your code where presentation matters belong: the stylesheets. NetteJS doesn't animate the transitioned elements directly in any way; instead, it just applies a given set of classes in a given order and it is up to you to specify the animations as CSS transitions in your stylesheet. This gives you all the flexibility of CSS while also being considerate of the user experience: CSS transitions are predictable for the browser and therefore the browser can employ optimisation techniques such as hardware acceleration etc. Check out the file src/css/nette-transitions.less to see two very basic transition implementations to give you some ideas :-)

To specify which elements should transition when a link is clicked or a form is submitted you can use the 'data-transition' attribute. Its value should be one or more comma-separated simple selectors targeting the elements you'd like to transition. "Simple selector" in this case means that the selector can only be a single ID or class selector - so you can only use things like '#snippet--content' or '.content-snippet', not advanced stuff like '#snippet-content > div + section.content'.

The three phases of navigating from page to page are as follows:
 - **The 'out' phase**: The AJAX request is sent and the classes 'transition-out' and 'transition-active' are added to all the transitioning elements.
 - **The 'middle' phase**: 300ms after the 'out' phase or when the AJAX request finishes loading, whichever comes later.
     - The 'transition-out' and 'transition-active' classes are removed from the transitioning elements and replaced with 'transition-middle'
     - The *PREPARE_TEARDOWN* and *RUN_TEARDOWN* phases are run for any snippets which are about to be removed from the page or updated with new content
     - Any snippets received in the AJAX response are applied to the page
     - The *PREPARE_SETUP* and *RUN_SETUP* phases of the snippets' lifecycle are run.
     - The 'update' event is fired on the Page service
 - **The 'in' phase**: The 'transition-middle' class is removed from the transitioning elements and replaced with 'transition-active' and 'transition-in'. 300ms later the 'transition-active' and 'transition-in' classes are removed again.

N.b. The transitions are managed by the 'transition' service which is defined in bootstrap with a single argument, whose value is 300. The value specifies the transition durations you may have noticed above and is global. The issue here is that even though the 'transitionEnd' event has pretty decent browser support these days, there is no way for the transition service to know how many 'transitionEnd' events it should really expect: the 'transitionEnd' event bubbles and based on the sequentially applied classes during the transition more than one 'transitionEnd' event may occur per each transitioned element (or none at all). This would make the transitions unpredictable and buggy.