Why on Earth do we still require our users to click "Next page &raquo;" in our apps in the year 2016 is beyond me. We as developers are perfectly capable of creating a better user experience than that. The Paginator widget is there to make it easy for us.

Basically it loads content as the user scrolls down. No rocket science here. This is how you use it:

First, you wrap the items in a dynamic snippet container and render the items themselves as dynamic snippets, e.g.:

```html
<h2>Items in category XYZ</h2>

<ul n:snippet="list" class="snippet-container" data-dynamic-mask="snippet--item-\d+" data-dynamic-element="li">
    {foreach $items as $item}
        <li n:snippet="item-{$item->id}">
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