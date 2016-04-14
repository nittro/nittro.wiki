Why on Earth do we still require our users to click "Next page &raquo;" in our apps in the year 2016 is beyond me. We as developers are perfectly capable of creating a better user experience than that. The Paginator widget is there to make it easy for us.

Basically it loads content as the user scrolls down. No rocket science here. There's a couple of options may choose from regarding how the widget gets new items and how it renders them; which option would apply best to your use-case is up to you.

### Before you begin

As usual with any JavaScript enhancements that you introduce to your page you need to bear in mind that the JS code may break, the user may have disabled JS altogether or the user may in fact be a search engine - your enhancements should be *progressive* in that they should fail gracefully and your site should work without them. In Paginator's case that means you would start with rendering your page as you usually would - you would accept the current page number from the request URL and render the corresponding items' HTML code in your template and you would probably also include some sort of paging controls at the start and end of your page. Only after the Paginator widget is loaded and successfully enabled would you remove the paging controls.

### Basic setup

```js
var paginator = di.create('paginator', { options: { ... } });
// don't forget to call paginator.destroy() when the user leaves
// the page, e.g. in a containing snippet's teardown()
```

### Paginator options

* `container`: The direct DOM parent of the items you wish to page through.
* `viewport`: The scrollable element within which Paginator should work. Usually this is the whole document, and that's Paginator's default; you can override this with any arbitrary element of your choosing and you can also specify 'auto' to make Paginator search for the closest ancestor of the `container` element which has either `overflow` or `overflow-y` set to `auto` or `scroll`.
* `currentPage`, `pageSize` and `pageCount` are pretty self-explanatory, I should hope.
* `margin` is a number in pixels telling Paginator how soon it should start rendering the previous / next page of items. The default is half the `viewport` element's height, and it means that as soon as the top / bottom edge of the `container` element gets closer to the top / bottom edge of the `viewport`, Paginator will start rendering the appropriate content. The default behaviour is usually snappy enough that the user shouldn't notice anything's happening.
* `items`: An array of raw item data which you can use if you'd rather dump all the items into the page at once instead of loading them using AJAX.
* `template` and `itemRenderer`: See [[Rendering items|Paginator#rendering-items]] below.
* `url`: Either a string with the `%page%` placeholder or a function accepting a page number and returning the corresponding URL. This URL is used both for loading additional items (if they haven't been already passed in using the `items` option) and for updating browser history as the user scrolls around.
* `history`: Boolean indicating whether Paginator should update browser history when the user scrolls from one page to the other. The default is true.

### Loading items

You have two options to choose from here: Paginator can request additional items on-demand as the user scrolls up and down, or you can dump *all* the items in the page source as JSON data upon the initial load and Paginator will use that instead. Needless to say that the latter option probably works best if you have a reasonably small dataset; but in theory it could work just as well if not better even with larger datasets. The difference in how Paginator is configured for these two scenarios is one line of JS code and ~3 lines of backend code, so you can test both.

### Rendering items
No matter *how* you choose to pass the data to Paginator, you must also decide *what* data you want to pass and *how* should Paginator use them to render the items. You can either render the items on the backend and pass HTML strings to Paginator; no further processing will be done to the items in that case, but please note that every item must contain exactly one root HTML element. Option two is to pass the items as an array of raw item data and render the HTML on the client-side. If your items don't require any additional logic when rendering, you can use the `template` option to specify a string which will be expanded with the item's data using the `%key%` notation. If you don't want to write a lot of HTML within your JS code, you can specify the item template in your HTML using e.g. the `<template>` element and pass the element's ID as the `itemRenderer` option instead. And lastly if your items require more advanced logic to render you can specify a function as the `itemRenderer` option; the function will be passed the item data and is expected to return either a DOM node or a HTML string.