You can extend NetteJS functionality by creating custom services tailored specifically for your page's needs. Let's take a look at an example to see how it's done. We'll build a simple service which will open any links with the 'lightbox' class in a lightbox instead of a new window. Let's assume for the sake of the example that jQuery and FancyBox have been loaded alongside NetteJS.

```js
// file 'js/App/Services/LightboxHelper.js'
_context.invoke('App.Services', function(DOM) {

    var LightboxHelper = _context.extend(function(page) {
        this._ = {
            page: page
        };

        this._.page.on('update', this._handleUpdate.bind(this));

    }, {
        _handleUpdate: function() {
            DOM.getByClassName('lightbox').forEach(this._initLink.bind(this));

        },

        _initLink: function(elem) {
            $(elem).on('click', function(evt) {
                evt.preventDefault();
                $.fancybox.open(this.href);

            });
        }
    });

    _context.register(LightboxHelper, 'LightboxHelper');

}, { DOM: 'Utils.DOM' });

// in bootstrap
var di = new Nette.DI.Context({
    ...
    services: {
        ...
        lightboxHelper: 'App.Services.LightboxHelper()!'
        ...
    }
    ...
});
```