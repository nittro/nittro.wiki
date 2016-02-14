To get up and running with Nittro in no time, copy the nittro.full.* files from the dist/ directory to somewhere within your document root. Then insert the assets in the &lt;head&gt; section of your layout template:

```html
<link rel="stylesheet" type="text/css" href="path/to/nittro.full.css" />
<script type="text/javascript" src="path/to/nittro.full.js" async defer></script>
```

And voilà, you have an AJAX website! Now you can start adding the `ajax` class to your links and forms to enable loading them via AJAX. Next, at the very least, check out the [[Backend considerations]] page to learn more about what you can do on the server-side to make Nittro integrate with your site even better. Or check out the [[Advanced setup]] if you need custom services in your website etc.

### A note on compatibility

This version of Nittro should be compatible with everything that supports ES5. That's some 96% of browsers currently in use, or everything that isn't IE <= 8. If you need more compatibility, you need to provide the appropriate polyfills yourself.
