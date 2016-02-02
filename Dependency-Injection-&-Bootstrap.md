Dependency Injection is great, we all know that. In NetteJS, there are two classes you can (and should) use to setup a dependency injection container: Nette.DI.Container and Nette.DI.Context. Nette.DI.Container is a mixin which can give any other class basic DIC capabilities for managing and injecting services; Nette.DI.Context is a class which implements this mixin and extends the functionality with parameters and factories.

### Nette.DI.Container
Basic example usage:

```js
var Container = _context.lookup('Nette.DI.Container');

// Let's create a basic Application class as an example
// of DIC usage
var Application = _context.extend(function(baseUrl) {
    this._ = {
        baseUrl: baseUrl
    };
}, {
    getBaseUrl: function() {
        return this._.baseUrl;
    }
});

// Now let's extend the Application class
// with the Container mixin:
_context.mixin(Application, Container);


var app = new Application('/myapp');
```

#### Container.addService(name, service)
Registers a service in the DI Container. A service can really be anything - an object, a function, a string even, anything you need.

```js
app.addService('ajax', new Nette.Ajax.Service());
```

#### Container.addDefinition(name, definition)
Registers a service definition in the DIC. A definition can either be a string or an object with the 'factory' property.

```js
app.addDefinition('ajax', 'Nette.Ajax.Service()');

// String definitions are parsed as Neon strings, which means
// you can provide arguments to your service constructors.
// Note the exclamation mark at the end of the definition string:
// that means the service should be created as soon as the
// container's runServices() method is called.
app.addDefinition('analytics', 'App.Services.GoogleAnalytics("UA-XXXXXXX-X")!');

// a definition can either be a string as shown
// in the previous example, or an object:
app.addDefinition('ajax', {
    factory: 'Nette.Ajax.Service()',
    setup: [
        '::addTransport(Nette.Ajax.Transport.Native())'
    ],
    run: true // this is equivalent to the "!"
              // in the previous example
});
```