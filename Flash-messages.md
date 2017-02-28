Remember this line of code from the Nette Sandbox layout template?

```latte
<div n:foreach="$flashes as $flash" n:class="alert, 'alert-' . $flash->type">
    {$flash->message}
</div>
```

This is the standard way to deal with flash messages in a traditional Nette application. When you start adding AJAX support to your app, you might be tempted to just wrap this code in a snippet and be done with it; but this presents several drawbacks:

* You'd need to remember to redraw that snippet on every request. Not just requests that _create_ the flash message, but _all_ the requests, because you'd want the flash message to disappear on the next page same as it did before you started adding AJAX support.
* Components can have flashes of their own, so if you use a component's own flash session, you'd also need to redraw the appropriate snippet of the component; again this would need to happen on every request that the component's HTML is still rendered on the front end (and that might get hard to keep track of from the server side).

Fortunately Nette automatically includes all flash messages in the payload when responding to AJAX requests and Nittro comes prepared to deal with them. If you don't care that flashes loaded over AJAX look different and are displayed elsewhere than flashes rendered on the server, you don't even need to do anything - just make sure that the messages aren't wrapped in a snippet so they don't get rendered twice (once in the template and once by Nittro), but other than that it works out of the box: flashes displayed by Nittro are floated along the top edge of the window similarly to how messages are displayed e.g. in Gmail.

But, as a matter of fact, you **should** care - the user experience in AJAX vs. non-AJAX scenarios should be consistent. And, again, Nittro can help with that: using the `n:flashes` Latte macro in the template will render your flashes on the server and decorate the container with a couple of attributes that Nittro will then use to render your messages the same way on the client side. In other words, all you need to do to make flash messages integrate with Nittro is replace the original code mentioned above with this:

```latte
<ul n:flashes></ul>
```

That's all! You've just improved your users' experience using _shorter_ code than you had before. How neat is that?

Optionally you can add the `data-flash-classes` attribute to the element `n:flashes` is applied to and Nittro will, predictably, add any classes specified that way to your messages (both rendered on the server and displayed by Nittro). Furthermore you can use the `%type%` placeholder within the class list which will be replaced with the message's type.

Flashes are automatically dismissed by Nittro after a timeout. The timeout is computed from the message length and it is only started after the user has interacted with the page since the message was displayed, so your users shouldn't miss important messages just because they left to grab a coffee while that ridiculously large PDF was uploading to your site. Messages rendered on the server are dismissed as well, of course.

### Floating messages

In some scenarios you might prefer a variant of flash messages called "floating" flash messages. These look a bit like Bootstrap's Tooltips: a balloon with a small arrow next to the element the message pertains to. Floating flashes are useful in scenarios where responding to a non-AJAX request would result in a different kind of feedback being provided to the user but a simple message is enough when handling an AJAX request.

An example could be an e-shop with the usual shopping cart widget in the top right corner: when the user adds an item to the cart, it might be enough to update the total cost of items in the cart and display an unobtrusive message informing the user that the action was successful and let them continue their shopping without further ado.

This could be implemented by having the method handling the update of the hypothetical Cart component redraw the snippet displaying the total amount and flashing a message saying something like "XYZ has been added to your cart". In the component's template you'd then have something like this:

```latte
<div n:flashTarget>
    <span n:snippet="amount">&euro; {$amount}</span>
</div>
```

The `n:flashTarget` macro will add the appropriate ID to the DIV so that Nittro can find it when displaying flashes for the component. Unlike the `n:flashes` macro it **won't** render the messages on the server: you should explicitly react differently to non-AJAX requests (for example by redirecting the user to a page showing the cart's contents).

There are four placement strategies for the message that Nittro will try, one by one, until one is found that would fit the message between the target element and the viewport's edges; these are `above`, `rightOf`, `below` and `leftOf`. If none of the strategies is successful, the message is floated along the top edge of the viewport instead. You can specify a preferred placement strategy using the `n:flashTarget`'s macro value (e.g. `n:flashTarget="below"`). Nittro will then attempt the specified strategy first, but if it couldn't fit the message in the available space, the other strategies will still be tried. By adding an exclamation mark after the strategy name you can limit Nittro to only choosing between the specified strategy and the global position along the top viewport edge; and further by adding _two_ exclamation marks you can force Nittro to always use the specified strategy, even if that would result in part or all of the message to overlap the viewport edges. Beware that in the last case a message may go completely unnoticed by the user because the target element might be scrolled too far out of the viewport.