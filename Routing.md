Nittro has built-in routing facilities which enable you to automatically trigger code when certain conditions are met. Currently there are two types of routes: DOM routes and URL routes. DOM routes match when an element or elements with a matching ID or class are present in the DOM; URL routes match when the current page URL conforms to a pattern.

### Nittro.Application.Routing.Router
The 'router' service implemented by the Nittro.Application.Routing.Router class listens for the 'setup' event of the 'page' service, which happens after snippets have been updated with new HTML but before the *PREPARE_SETUP* and *RUN_SETUP* phases of the snippets' lifecycles have been passed. Routes are created using the Router.getDOMRoute(selector) and Router.getURLRoute(mask) methods and listening to a match on a route is as simple as listening to the 'match' event on the route object.

#### Nittro.Application.Routing.DOMRoute
A DOM route accepts one or more simple selectors ('.class', '#id' or '#id .class') separated by a comma and matches every time at least one matching element is found in the DOM tree. The 'data' property of the 'match' event is an array of all matching elements. Note that if you want to add setup and / or teardown handlers for a snippet matched using a DOM route you might accidentally attach the handlers multiple times if the snippet isn't updated during a page update. A simple way to avoid this is to check if the handlers have already been attached, for example like this:

```js
var setup = false;

di.getService('router').getDOMRoute('#snippet--content')
    .on('match', function(evt) {
        if (setup) return;
        setup = true;

        di.getService('page').getSnippet('snippet--content')
           .setup(function() {
               // perform setup tasks
           })
           .teardown(function() {
               setup = false;
           });
    });
```

#### Nittro.Application.Routing.URLRoute
URL routes are specified using masks similar to those used by the Nette\Application\Routing\Route class. Parameters are specified using &lt; and &gt; and may optionally contain a regular expression to fine tune which URLs may match and a style identifier which allows processing the matched parameters globally before they are passed to the 'match' event handlers. All parameters matched by the route mask are merged with query string parameters and the resulting object is passed to the event handlers as the 'match' event's 'data' property. For example:

```js
di.getService('router').getURLRoute('article/&lt;id \d+ #int&gt;[/&lt;action&gt;]')
    .on('match', function(evt) {
        // evt.data.id is an integer
    });
```

The default parameter styles are 'int', 'float' and 'bool'. 'int' and 'float' are pretty self-explanatory and 'bool' converts the parameter to false if it matches an empty string, the string '0' or the string 'false', true otherwise. You can register additional parameter styles in the static property 'styles' of the URLRoute class. A parameter style is essentially a callback function which accepts the raw urldecoded string and should return the processed value.
