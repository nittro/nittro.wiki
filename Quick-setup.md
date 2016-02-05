To get up and running with NetteJS in no time, copy the files from the dist/ directory to somewhere within your document root, along with the src/js/bootstrap.js file. Edit the copy of the bootstrap.js file if needed. Also copy the netteForms.js asset from the Nette/Forms package to somewhere within your document root; in this copy, delete or comment out the call to `global.Nette.initOnLoad()` at the start of the file because NetteJS does that for you automatically and in a better fashion than the netteForms.js script does. Then insert the assets in the &lt;head&gt; section of your layout template:

```html
<link rel="stylesheet" type="text/css" href="path/to/nette.min.css" />
<script type="text/javascript" src="path/to/netteForms.js"></script>
<script type="text/javascript" src="path/to/nette.min.js" async defer></script>
<script type="text/javascript" src="path/to/stack-async.min.js" async defer></script>
<script type="text/javascript" src="path/to/bootstrap.js" async defer></script>
```

And voilà, you have an AJAX website! Of course you can (and should) combine all the JS files into a single one along with any other scripts you need for your site, but that's up to you.

Next, at the very least, check out the [[Backend considerations]] page to learn more about what you can do on the server-side to make NetteJS integrate with your site even better.