Making your site truly interactive often requires you to write JavaScript code specific to a given view or component. Making your site load fast on the other hand implies that you include your client-side libraries asynchronously, at the very least using the HTML script tag's 'async' and 'defer' attributes. That has an unfortunate side-effect: your libraries cannot be depended upon to be loaded by the time the browser hits your inline JavaScripts in your view and component templates.

Inline JavaScript is also recently being frowned upon in light of the new Content Security Policy best practices. Essentially you shouldn't even think about using inline JavaScript if you care about security at all, or so would the CSP advocates have you believe. The decision is ultimately up to you, but you have basically two options: 
 - Either you can include all of your client-side scripting in a site-wide JS package which contains your libraries; this has the downside of resulting in a potentially overlarge bulk of code which needs to be loaded upon the first pageload *on top* of your libraries, most of which won't get used for the page being shown, and also it leads you to separate your JavaScript code from the template code which it animates, leading to possible issues of sustainability and comprehensibility of your code. After all, often the raw HTML code in the template wouldn't work at all without the scripts that bring it to life - they are as much part of the presentation logic as the HTML code itself.
 - Option two is to give the CSP the finger. You don't need to go so far as to ditch CSP completely - you could use a service which would snap a sha256 hash of your inline JS as it is rendered and then selectively whitelist it in your CSP headers on demand. But this option still leaves you with the issue of asynchronously loaded libraries not being available when the code needs them.

And that's what _stack is for. _stack is more of a development pattern than an actual library; the minified code of the _stack library is under 500 Bytes before gzipping, or just under 700 Bytes for the async version. The idea is basically this: as early in your layout template as possible (e.g. right after the opening &lt;head&gt; tag) run an inline JavaScript code which registers a plain JS Array called '_stack' in the global scope. Wrap any inline code you wish to run in your templates in a closure and instead of calling that closure directly use the '_stack' array's `push()` method to push it on top of the array.

The _stack library, once loaded, will execute all functions that have been thus pushed onto the stack so far, and then it will replace the array's `push()` method with one that will execute any code pushed onto the stack immediately instead of placing it at the top of the stack. Therefore all code that appears inline in the page upon the initial page load gets deferred until the _stack library is run (and the async version of the _stack library won't run the code until the _context library is loaded, and Nittro along with it) and any code inserted into the page further down the road (e.g. code included in snippets applied to the page when an AJAX request loads) will get executed immediately (as all the needed libraries are already present). That's all it takes!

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
