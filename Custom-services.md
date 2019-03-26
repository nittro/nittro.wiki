You can extend Nittro functionality by creating custom services tailored specifically for your page's needs. Let's take a look at an example to see how it's done. We'll build a simple service which will open any links with the 'lightbox' class in a lightbox instead of a new window. Let's assume for the sake of the example that jQuery and FancyBox have been loaded alongside Nittro. First we need to define a class that will provide our service. This is how you do that in Nittro:

```js
// file 'js/App/Services/LightboxHelper.js'

// This executes the closure passed as the second argument
// in the "namespace" App.Services and imports the DOM library
// from Utils.DOM (the mapping of the import is at the very end
// of the file - the third argument to _context.invoke). It's
// actually exactly the same thing as specifying a namespace
// and a use statement at the beginning of a PHP file.
_context.invoke('App.Services', function(DOM) {

    // This is how you define a class. The first argument to
    // _context.extend would be the parent class, but it's
    // been omitted here. The second argument is the constructor
    // and the third is a map of the class's methods.
    var LightboxHelper = _context.extend(function(snippetManager) {

        // This is a convention for keeping "private" data
        // of a class, since JavaScript doesn't have private
        // or protected properties.
        this._ = {
            snippetManager: snippetManager
        };

        this._.snippetManager.on('after-update', this._handleUpdate.bind(this));

    }, {
        _handleUpdate: function() {
            DOM.getByClassName('lightbox')
                .filter(function(elem) { return !DOM.getData(elem, 'lightbox-initialised'); })
                .forEach(this._initLink.bind(this));
        },

        _initLink: function(elem) {
            // This is to prevent initialising the element again
            // if it stays in the page longer than till the next update
            DOM.setData(elem, 'lightbox-initialised', true);

            $(elem).on('click', function(evt) {
                evt.preventDefault();
                $.fancybox.open(this.href);
            });
        }
    });

    // This is how you register the class in the current
    // namespace - the class will now be available for import
    // as 'App.Services.LightboxHelper'.
    _context.register(LightboxHelper, 'LightboxHelper');

}, { DOM: 'Utils.DOM' }); // Here's the import map mentioned earlier.
```

Now you need to add your service to your build _after_ Nittro, but _before_ the bootstrapping code is run. There's a few ways to do that, but most of them end up _somehow_ using the Nittro builder and referencing the file defining your service class in the `libraries.js` array (even the online builder at https://nittro.org/download would do this). The final step is to register your service in the Nittro DI container. This can be done using the `bootstrap` option of the Nittro builder (Bootstrap Options in the online builder) - just specify your service in the `services` section like this:

```javascript
var options = {
    // ...
    bootstrap: {
        services: {
            lightboxHelper: 'App.Services.LightboxHelper()!'
        }
    }
};
```

The online builder uses the NEON syntax for the bootstrap options, but the semantics are just the same. The `!` at the end of the declaration means "run automatically", otherwise the service wouldn't get automatically created at the first page load (Nittro is just sooo _lazy_).