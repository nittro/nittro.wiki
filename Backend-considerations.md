NetteJS is written to make things *easier* for you as a developer, not harder. That means that there is very little you need to do on the server side of things to make NetteJS work: it should pretty much work out of the box, provided that you invalidate your snippets properly. NetteJS will do the rest: load everything via AJAX, apply your snippets to the page, update the browser history, follow redirects, display any flash messages you send along with your requests etc. There is, however, a couple of things I thought I should mention.

### Redirects

NetteJS loads any local redirects using AJAX. If you want to prevent this behaviour for some reason, you can send the 'allowAjax' flag set to false in the payload and a full redirect will occur instead.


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
By default, when the response from a presenter is sent using the sendPayload() method (which is also used for redirects during AJAX requests), flash messages aren't passed along with the payload. If you want NetteJS to display your flash messages, you need to pass the messages in the payload manually. This is easily remedied in a base presenter as well, just override the sendPayload() method as follows:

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
If a page *isn't* loaded via AJAX you need to use a different mechanism to pass the flash messages to NetteJS in order to create the same user experience as if the page were loaded using AJAX. NetteJS has a built-in mechanism for exactly that: create a HTML script tag in your layout template, set the 'type' attribute to 'application/json' and add the 'flashes-src' class. Encode your entire flash session as JSON as the tag's content. On every page update (including the initial page load) NetteJS will find all elements with the 'flashes-src' class and display any flash messages stored within. The element will be removed afterwards to prevent displaying the same messages twice.

You can use this mechanism exclusively and avoid overriding the sendPayload() method in your base presenter, just make sure to wrap the script tag in a snippet which you redraw on *every* page load, otherwise your flash messages may fail to be displayed.