Why on Earth do we still require our users to click "Next page &raquo;" in our apps in the year 2016 is beyond me. We as developers are perfectly capable of creating a better user experience than that. The Paginator widget is there to make it easy for us.

Basically it loads content as the user scrolls down. No rocket science here. This is how you use it:

### Option one: dynamic snippets

First, you wrap the items in a dynamic snippet container and render the items themselves as dynamic snippets, e.g.:

```html
<h2>Items in category XYZ</h2>

<ul n:snippet="list" class="snippet-container" data-dynamic-mask="snippet--item-\d+" data-dynamic-element="li">
    {foreach $items as $item}
        <li n:snippet="item-$item->id">
            <h4>{$item->name}</h4>
            <!-- ... item listing ... -->
        </li>
    {/foreach}
</ul>
```

Next add a signal handler to the underlying presenter and have the signal handler redraw the `list` snippet:
```php
    ...
    public function handleLoadPage($p) {
        $this->redrawControl('list');
        $this->payload->postGet = true;
        $this->payload->url = $this->link('this');
    }
    ...
```

And in the render method load the appropriate list of items for the current page:
```php
    ...
    public function renderCategory($p = 1) {
        $this->template->items = $this->db->getItemsByPage($p);
        $this->template->page = $p;
    }
    ...
```

All right, that's the backend covered. And in your frontend code add the following after the dynamic snippet container:
```html
<script type="text/javascript">
_stack.push([
    function(di, Paginator) {
        var paginator = null;

        di.getService('page').getSnippet('snippet--list')
            .setup(function(elem) {
                paginator = new Paginator(di.getService('page'), {
                    container: elem,
                    items: {link loadPage! p => '%page%'},
                    currentPage: {$page}
                });
            })
            .teardown(function() {
                paginator && paginator.destroy();
                paginator = null;
            });
    },
    {
        Paginator: 'Nittro.Widgets.Paginator'
    }
]);
</script>
```

It's a good idea to add the regular links for other pages for the sake of search engines and later in the setup method of the snippet hide those links (or at least the links including and after the current page).

### Option two: client-side rendering

In some cases it might suit you better to load all the items upon the first page load and only render the items appropriate to the current page in the backend while passing the rest of the items' data to the client side code and leave rendering those items to the Paginator. In that case you don't need the signal handler in your presenter and your items don't need to be dynamic snippets. This is how the code would look in this scenario:

***** Presenter render method
```php
    ...
    public function renderCategory($p = 1) {
        $itemsPerPage = 30;
        $this->template->items = $this->db->getAllItems();
        $this->template->currentItems = array_slice($this->template->items, ($p - 1) * $itemsPerPage, $itemsPerPage);
        $this->template->page = $p;

    }
    ...
```

***** Template code:
```html
<ul n:snippet="list">
    {foreach $currentItems as $item}
        <li>
            <h4>{$item->title}</h4>
            <!-- ... item listing ... -->
        </li>
    {/foreach}
</ul>

<template id="item-template">
    <li>
        <h4>%title%</h4>
        <!-- ... item listing ... -->
    </li>
</template>

<script type="text/javascript">
_stack.push([
    function(di, Paginator) {
        var paginator = null;

        di.getService('page').getSnippet('snippet--list')
            .setup(function(elem) {
                paginator = new Paginator(di.getService('page'), {
                    container: elem,
                    items: {$items}, // pass ALL items here
                    currentPage: {$page},
                    template: 'item-template' // pass the ID of the template element here
                });
            })
            .teardown(function() {
                paginator && paginator.destroy();
                paginator = null;
            });
    },
    {
        Paginator: 'Nittro.Widgets.Paginator'
    }
]);
</script>
```

Properties of the items in the template are expanded similarly to parameters in the DI Context, e.g. `%title%` would expand to `$item->title`, `%picture.url%` would expand to `$item->picture->url` and so on. Note also that the `<template>` element isn't supported in some browsers (like for example all versions of MSIE up to and including version 11), so to make this work in a cross-browser manner you'll need some polyfills.

One of the differences in behaviour using this technique is that there are no additional AJAX requests to load more items; on the other hand the history isn't updated as later items get loaded, which might be either good or bad for you.