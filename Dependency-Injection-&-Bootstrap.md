Dependency Injection is great, we all know that. In Nittro, there are two classes you can (and should) use to setup a dependency injection container: Nittro.DI.Container and Nittro.DI.Context. Nittro.DI.Container is a mixin which can give any other class basic DIC capabilities for managing and injecting services; Nittro.DI.Context is a class which implements this mixin and extends the functionality with parameters and factories.

### Nittro.DI.Container
Basic example usage:

```js
var Container = _context.lookup('Nittro.DI.Container');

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
app.addService('ajax', new Nittro.Ajax.Service());
```

#### Container.addServiceDefinition(name, definition)
Registers a service definition in the DIC. A definition can either be a string or an object with the 'factory' property.

```js
app.addServiceDefinition('ajax', 'Nittro.Ajax.Service()');

// String definitions are parsed as Neon strings, which means
// you can provide arguments to your service constructors.
// Note the exclamation mark at the end of the definition string:
// that means the service should be created as soon as the
// container's runServices() method is called.
app.addServiceDefinition('analytics', 'App.Services.GoogleAnalytics("UA-XXXXXXX-X")!');

// a definition can either be a string as shown
// in the previous example, or an object:
app.addServiceDefinition('analytics', {
    factory: 'App.Services.GoogleAnalytics("UA-XXXXXXX-X")',

    // optional service setup tasks to be called
    // when the service is created
    setup: [
        '::trackPageView()',
        function(page) {
            page.on('update', this.trackPageView.bind(this));
        }
    ],

    // this is equivalent to the "!"
    // in the previous example
    run: true
});
```

#### Container.hasService(name), Container.getService(name), Container.isServiceCreated(name)
These are pretty straightforward:

```js
app.hasService('ajax'); // true
app.hasService('foobar'); // false

app.isServiceCreated('ajax'); // false

app.getService('ajax'); // instance of Nittro.Ajax.Service
app.getService('foobar'); // throws an Error

app.isServiceCreated('ajax'); // true
```

#### Container.invoke(callback[, args[, thisArg]])
The Container.invoke() method can be used to call a function, injecting services from the container as arguments. The optional 'args' argument can be either an Array of additional arguments which will then be injected according to their position or a plain object, which will inject arguments based on the property name. If 'thisArg' is specified, 'this' will be set to that value inside the callback. The container itself can be injected using the 'container' service name.

```js
app.invoke(function(ajax, url) {
    // ...
}, {url: 'http://google.com'});

var args = [];
args[1] = 'http://google.com';
app.invoke(function(ajax, url) {
    // ...
}, args);

app.invoke(function(container) {
    // app === container
});
```

#### Container.runServices()
Creates all services defined with the run flag.

### Nittro.DI.Context
The Nittro.DI.Context class implements the Nittro.DI.Container mixin and extends it with the following functionality:

#### Nittro.DI.Context([config])
The class constructor accepts an optional config object which can have the following keys:
 - 'params': parameters which can be injected to services or retrieved using the Context.getParam() method
 - 'services': an object containing service definitions as you would pass them to the Container.addServiceDefinition() method
 - 'factories': an object containing factory definitions

Factories differ from services in that they should return a new instance of an object each time they're invoked whereas service instances are shared throughout the application.

#### Context.hasParam(name), Context.getParam(name), Context.setParam(name, value)
The methods for parameter manipulation and retrieval. The 'name' argument is a string which can include dots to denote parameter hierarchy. Example:

```js
var context = new Nittro.DI.Context({
    params: {
        baseUrl: '/myapp',
        user: {
            id: 34,
            name: 'Joe Black'
        }
    }
});

context.getParam('user'); // { id: 34, name: 'Joe Black' }
context.getParam('user.name'); // 'Joe Black'
context.hasParam('baseUrl'); // true

context.setParam('user.id', 56);
context.getParam('user'); // { id: 56, name: 'Joe Black' }
```

#### Context.hasFactory(name), Context.addFactory(name, callback[, params]), Context.create(name[, args])
Methods for factory manipulation.

```js
context.addFactory('getRequest', function(ajax, method, url) {
    return ajax.createRequest(url, method);
}, { method: 'GET' });

context.hasFactory('getRequest'); // true

var request = context.create('getRequest', { url: '/myapp/test' });
```

#### Parameter injection in service definitions
Service definitions and factories in the Context class can make use of parameter injection similarly to service injection.

```js
var context = new Nittro.DI.Context({
    params: {
        analyticsId: 'UA-XXXXXXX-X',
        user: {
            id: 34,
            name: 'Joe Black'
        }
    },
    services: {
        analytics: 'App.Services.GoogleAnalytics(%analyticsId%, %user.id%)',
    }
});
```

### Bootstrap
There is an example bootstrap in the Nittro repo which you can use as a basis of your own bootstrap. It's located at src/js/bootstrap.js and it defines all the requisite minimum services to make all Nittro core functions work instantly when you drop it in your page. It creates a DI container and registers it in _context as 'di' to be later used in your other application scripts. Check the file to see how it works and what it does, it's really quite straightforward.
