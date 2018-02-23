Making your site truly interactive often requires you to write JavaScript code specific to a given view or component. Making your site load fast on the other hand implies that you include your client-side libraries asynchronously, at the very least using the HTML script tag's `async` and `defer` attributes. That has an unfortunate side-effect: your libraries cannot be depended upon to be loaded by the time the browser hits your inline JavaScripts in your view and component templates.

And that's what `_stack` is for. `_stack` is more of a development pattern than an actual library; the minified code of the `_stack` library is under 500 Bytes before gzipping. The idea is basically this: as early in your layout template as possible (e.g. right after the opening &lt;head&gt; tag) run an inline JavaScript code which registers a plain JS Array called `_stack` in the global scope. Wrap any inline code you wish to run in your templates in a closure and instead of calling that closure directly use the `_stack.push()` method to push it on top of the array.

Usually you'd include the `_stack` library at the end of your main JS file (which is just what the Nittro builder does, if `_stack` is enabled). The library, once loaded, will execute all functions that have been pushed onto the stack so far, and then it will replace the array's `push()` method with one that will execute any code pushed onto the stack immediately instead of placing it onto the stack. Therefore all code that appears inline in the page upon the initial page load gets deferred until the `_stack` library is run and any code inserted into the page further down the road (e.g. code included in snippets applied to the page when an AJAX request loads) will get executed immediately (as all the needed libraries are already present). That's all it takes!

An overview which might give you a better idea of the code flow:

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8" />

        <!-- register the global _stack array -->
        <script type="text/javascript">var _stack = [];</script>

        <!-- other head section stuff -->

        <!-- load the JS libraries - includes jQuery, nittro.min.js and stack.min.js -->
        <script type="text/javascript" src="js/libs.min.js" async defer></script>
    </head>
    <body>
        <div id="snippet--content">
            <div id="snippet-mycomponent-show">
                <script type="text/javascript">
                    // at this point, the libraries aren't probably loaded,
                    // but doing this uses an array that is sure to exist
                    // while not actually running the function that gets
                    // pushed onto it, so there is no risk of failing due
                    // to not-yet-loaded libraries...
                    _stack.push(function () {
                        // ... but since stack.min.js is the last library
                        // in the combined file, at the time it runs, all
                        // other libraries have already been loaded,
                        // so this will run just fine:
                        $('#snippet-mycomponent-show').remove();
                    });
                </script>
            </div>
        </div>
    </body>
</html>
```

## A note about Content Security Policy

"Inline JavaScript is not safe!" I hear you yell. Well, it depends largely on you and how you write your code. But if you do feel like you should start using CSP to make your site even more secure than your already bulletproof coding habits, Nittro & Nette have you covered: Nette has CSP support built-in (you just need to enable it in your app's `config.neon`) and provided that you apply the `n:nonce` Latte macro to your inline `<script>` tags, Nittro will pick that right up and it should Just Work. The only requirement is that at least one `<script>` tag with the `n:nonce` attribute should be present in the DOM when Nittro loads.. but guess what: using the `_stack` library already requires you to include exactly the right candidate: the `<script>` tag that defines the `_stack` array. So just put a `n:nonce` there and you're all set!