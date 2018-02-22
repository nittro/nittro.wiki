_context is a small utility tool implementing the basic features Nittro is built on top of: a simple OOP pattern for creating and extending classes, namespace management tools and the loading of additional resources.

### OOP

JavaScript (at least until EcmaScript 6) doesn't support OOP patterns such as classes, inheritance and mixins in a way languages like PHP do. It does, however, support _prototype_ inheritance. The _context utility leverages the prototype inheritance chain to mimic the more usual OOP patterns. There are two methods that facilitate the creation of classes and a basic mixin functionality.

#### _context.extend([parent, ]constructor, proto)
The _context.extend() method takes a constructor (a simple JavaScript function) and a plain object and extends that constructor's prototype with properties from the proto object. An optional parent may be specified when extending an existing class is desired. An example:

```js
var Person = _context.extend(function(gender, name) {

    // A common pattern in Nittro is that all of an object's data that is
    // considered private is stored under the '_' (underscore) property
    this._ = {
        gender: gender,
        name: name
    };

    this._checkGender(gender);

}, {
    // Static properties and / or methods can be specified
    // using the special 'STATIC' key in the proto object
    STATIC: {
        GENDER_MALE: 'male',
        GENDER_FEMALE: 'female'
    },

    getGender: function() {
        return this._.gender;
    },

    getName: function() {
        return this._.name;
    },

    // As a convention, private methods of a class
    // are prefixed with an underscore
    _checkGender: function(gender) {
        if (gender !== Person.GENDER_MALE && gender !== Person.GENDER_FEMALE) {
            throw new Error('Invalid gender specified: ' + gender);

        }
    }
});

// Now you can create an instance of the Person class as usual:
var joe = new Person(Person.GENDER_MALE, 'Joe Black');
console.log(joe.getName());


// Extending an existing class works similarly,
// only now we make use of the optional 'parent' argument:
var Superhero = _context.extend(Person, function(gender, name, powers) {

    // The parent class is available in the extended class
    // under the static property 'Super'. Calling the parent
    // constructor would look like this:
    Superhero.Super.call(this, gender, name);

    // Notice that in the extending class the private data collection
    // under the '_' property has already been defined by the call
    // to the parent constructor, so we only have to define the
    // additional properties
    this._.powers = powers;

}, {
    getName: function() {
        // Calling a parent method is similar to calling the
        // parent constructor:
        return 'Super' + Superhero.Super.prototype.getName.call(this);

    },

    getPowers: function() {
        return this._.powers;
    }
});

var superJoe = new Superhero(Person.GENDER_MALE, 'Joe Black', 'make deadly serious faces');
console.log(superJoe.getName()); // 'SuperJoe Black'
console.log('Joe can ' + superJoe.getPowers()); // 'Joe can make deadly serious faces'
```

#### _context.mixin(target, source[, map])
Mixins are great for extending the functionality of existing classes without creating new classes, with the added benefit that a single mixin can be used to extend multiple classes independently. The _context.mixin() method takes the target constructor as the first argument and a plain object containing the mixin methods and properties as the second, with an optional plain object third argument which can be used to rename source properties to avoid conflicts with existing target properties. Example:
```js
_context.mixin(Person, {
    setAge: function(age) {
        this._.age = age;
    },
    getAge: function() {
        return this._.age;
    }
});

// A side benefit of the nature of prototype chains is that
// even though we have extended the Person class with our mixin,
// the methods from our mixin are available in all the classes
// that extend from the Person class as well:
superJoe.setAge(27);
console.log(superJoe.getAge()); // 27
```

### Namespace management
The _context utility provides an internal namespace structure and a couple of tools to manage this structure and make use of it. Internally, namespaces are just plain objects.

#### _context.register(constructor, name)
Registers the class specified by the 'constructor' argument under 'name'. 'name' can either be a fully qualified namespace name using the dot notation you'd use to access objects and properties in JavaScript regularly, or it can be just a name without a namespace specification, in which case _context registers the class in the current namespace (more on that later). Example:

```js
_context.register(Person, 'DataStructures.Person');
_context.register(SuperHero, 'DataStructures.SuperHero');
```

#### _context.lookup(className)
Retrieves the class specified by 'className'. 'className' must always be a fully qualified namespace name, the current namespace isn't taken into consideration. Example:

```js
var Person = _context.lookup('DataStructures.Person');
var joe = new Person(Person.GENDER_MALE, 'Joe Black');
```

#### _context.lookupClass(obj)
Retrieves the class name of the specified constructor or instance, if it was previously registered using _context.register(). Example:

```js
console.log(_context.lookupClass(Person));  // 'DataStructures.Person'
console.log(_context.lookupClass(superJoe); // 'DataStructures.Superhero'
```

#### _context.invoke([namespace, ]callback[, imports])
Invokes 'callback' setting 'this' to the given 'namespace' (default is global, or top level, namespace), injecting callback's arguments with classes specified in the 'imports' argument or the given namespace or the top level namespace. Example:

```js
_context.invoke(function(Superhero) {
    var joe = new Superhero('male', 'Joe Black', 'make deadly serious faces');

    // 'this' is the global namespace, meaning we can access namespaced
    // classes like this:
    console.log(this.DataStructures.Person.GENDER_MALE); // 'male'

}, {
    Superhero: 'DataStructures.Superhero'
});

// By invoking the callback in an appropriate namespace
// we can omit the imports:
_context.invoke('DataStructures', function(Superhero) {
    var joe = new Superhero('male', 'Joe Black', 'make deadly serious faces');

    // 'this' is now set to the 'DataStructures' namespace:
    console.log(this.Person.GENDER_MALE); // 'male'

});
```

### Loading resources
External resources can be loaded on demand using the _context.load() method.

#### _context.load(url[, url...])
The _context.load() method takes a list of URLs and loads them using XmlHttpRequest. The URLs may link to JavaScript files or stylesheets. The resources may be loaded in parallel, but they are always executed in the order they were specified.

JavaScript files are executed in the global scope; they are appended as inline scripts at the end of the head element. This is needed to ensure the correct execution order, but also presents several drawbacks:
 - The executed script doesn't know the URL it was loaded from (because there is no 'src' attribute); some libraries depend on this to determine the location of additional resources, for example tinyMCE. Usually there are ways to set the base URL for such libraries arbitrarily.
 - Inline scripts may be completely disabled using Content Security Policy headers. Nittro tries to be smart around CSP - it automatically applies `nonce` attributes to inline scripts loaded using AJAX (provided of course that the scripts had a valid `nonce` in the first place) - and this is true for scripts and stylesheets loaded using `_context.load()` as well - but it will only work if your CSP includes a `nonce` and if there is at least one `<script>` element with the correct `nonce` on the page when Nittro loads.

You can also specify one or more functions in the argument list. The function will be called in the correct order depending on its position in the argument list, same as any externally loaded resource would: after all the URLs before it have been loaded and executed and before any that may come after it. The function is passed a single argument: a dequeue callback that should be called when the function wants to signal it is done doing whatever it was doing and the queue can move on to the next item.

The _context.load() method returns a Promise, meaning that you can react to the outcome of the whole queue asynchronously using the then() method.

Example:

```js
_context.load(
    '/js/tinymce/tinymce.min.js',
    function(cb) { tinyMCE.baseURL = '/js/tinymce'; cb(); },
    '/js/setup-editor.js'
).then(function() {
    console.log('tinyMCE is ready');
}, function() {
    console.log('tinyMCE failed to load');
});
```
