Nittro is written to make things *easier* for you as a developer, not harder. That means that there is very little you need to do on the server side of things to make Nittro work: it should pretty much work out of the box, provided that you invalidate your snippets properly. Nittro will do the rest: load everything via AJAX, apply your snippets to the page, update the browser history, follow redirects, display any flash messages you send along with your requests etc. There is, however, a couple of things I thought I should mention. This page assumes you're using the `nittro/nette-bridges` Composer package as outlined in the [[Quick start]] section.

### Redirects

Nittro loads any local redirects using AJAX. If you want to prevent this behaviour for some reason, you can send the 'allowAjax' flag set to false in the payload and a full redirect will occur instead. With the Nette bridge you can use the `$presenter->disallowAjax()` shortcut to do this.

A different scenario may be if you want to perform a so-called 'POST-GET' redirect: a form has been submitted, you've performed the requested backend operations and now, to prevent the user from resending the form by refreshing his or her browser window, you need to redirect the user to a new page. With an AJAX-driven website, you don't, strictly speaking, need to do _exactly_ that. What you need to do is make the browser *think* it ended up on the page you'd have redirected to, and you don't need an actual redirect for that. You can just send a 'postGet' = true flag in your payload along with an 'url' field set to the URL that you'd like to redirect to and Nittro will push *this* URL onto the browser history stack instead of the original URL the form submitted to. Using the Nette bridge you can do just that by calling the `$presenter->postGet()` method, which takes the same arguments as the `$presenter->redirect()` method and has the added benefit of doing a standard HTTP 302 redirect in case the request wasn't made using AJAX.

The nice thing about this approach is that the request can finish processing normally - you can add 'postGet' = true and 'url' = $presenter->link('this') to the payload and continue invalidating snippets and preparing templates to render. Not only this means saving one whole roundtrip from the client to the server, but it's also useful because you don't need to remember until the next request just what you need to redraw because in the *first* request you already know.

Consider adding a new entry to a list of comments: you have just saved the new comment to the database and normally you would redirect the user to a new page, which would pretty much result in a large part of the page being resent to the browser and rerendered. Instead you can make your comments be dynamic snippets, and after the new comment has been saved, you can just do `$this->payload->postGet = true;` and `$this->payload->url = $this->link('this');` in your presenter, then assign the newly created comment to your template (and don't load the whole list of comments so that the only dynamic snippet that gets rendered is the new comment) and tell the component which renders the comment list to redraw the list - Nette will render only the one dynamic snippet and send it to the browser along with the 'postGet' flag and the 'url' in your payload and Nittro will do the rest! How neat is that?


### Snippet invalidation

In my experience I've found that there is a simple pattern the backend can follow to automate snippet invalidation under certain conditions. Your mileage may vary of course, but it's something I thought I could share to give you a starting point. In your base presenter class:
 1. Create a private property $signalled = false
 2. Create a protected or public method isSignalled() which returns this property
 3. In the startup() method set this property to `$this->getSignal() !== null`
 4. Run the following code in the afterRender() method:

```php
if ($this->isAjax() && !$this->isControlInvalid() && !$this->isSignalled()) {
    // redraw all the snippets that should be updated
    // on any regular page load
    $this->redrawControl('content');

}
```

The behaviour this accomplishes is such that on a regular request to a presenter's action all the necessary content gets invalidated automatically (unless you invalidate any snippets manually in the render method), while if the presenter or any component receives a signal, it's up to the signal receiver to decide which snippets to invalidate. This works great for me as a general pattern because it keeps me from repeated redrawControl() calls in the presenter render methods which I could easily forget about.

### Flash messages
By default, when the response from a presenter is sent using the sendPayload() method (which is also used for redirects during AJAX requests), flash messages aren't passed along with the payload. If you want Nittro to display your flash messages, you need to pass the messages in the payload manually. This is easily remedied in a base presenter as well, just override the sendPayload() method as follows:

```php
public function sendPayload() {
    if ($this->hasFlashSession()) {
        $flashes = $this->getFlashSession();
        $this->payload->flashes = iterator_to_array($flashes->getIterator());
        $flashes->remove();

    }

    parent::sendPayload();

}
```

#### Flash messages in non-AJAX requests
If a page *isn't* loaded via AJAX you need to use a different mechanism to pass the flash messages to Nittro in order to create the same user experience as if the page were loaded using AJAX. Nittro has a built-in mechanism for exactly that: create a HTML script tag in your layout template, set the 'type' attribute to 'application/json' and add the 'flashes-src' class. Encode your entire flash session as JSON as the tag's content. On every page update (including the initial page load) Nittro will find all elements with the 'flashes-src' class and display any flash messages stored within. The element will be removed afterwards to prevent displaying the same messages twice.

You can use this mechanism exclusively and avoid overriding the sendPayload() method in your base presenter, just make sure to wrap the script tag in a snippet which you redraw on *every* page load, otherwise your flash messages may fail to be displayed.
