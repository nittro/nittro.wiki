NetteJS includes a small set of utility classes to simplify some repeated tasks.

### Utils.HashMap
The HashMap class provides a functionality similar to PHP arrays. Regular JavaScript arrays can only have numeric indices and JavaScript objects which are often used in place of associative arrays don't guarantee the properties to stay in the same order you set them. Enter HashMap.

#### HashMap([src]) constructor
Creates a new HashMap. The optional 'src' argument may either be an array, a plain object or another HashMap. If a 'src' argument is passed, a shallow copy is imported, meaning any objects within the 'src' argument are shared between the new HashMap and the original 'src' object.

#### HashMap.length
Returns, quite predictably, the number of items stored in the HashMap.

#### HashMap.isList()
Returns true if all items in the HashMap have numeric keys.

#### HashMap.clone([deep])
Creates a clone of the HashMap. If 'deep' is true, any values which are HashMap instances are also cloned, otherwise they are shared between the original HashMap and the new clone.

#### HashMap.merge(src)
Merges the 'src' argument into the HashMap. Values from 'src' override values with the same keys in the HashMap.

#### HashMap.append(src)
Appends the 'src' argument to the HashMap. Values from 'src' with the same non-numeric keys override existing values in the HashMap; values with numeric keys are appended at the end under new keys.

#### HashMap.push(value[, ...])
Pushes all the arguments onto the end of the HashMap.

#### HashMap.pop()
Removes the last element from the HashMap and returns its value. Returns null if the HashMap is empty.

#### HashMap.shift()
Removes the first element from the HashMap and returns its value. Returns null if the HashMap is empty. If the first entry was stored under a numeric key, all remaining numeric keys are shifted to the left.

#### HashMap.unshift(value[, ...])
Inserts all the arguments at the beginning of the HashMap, shifting the numeric keys of later items.

#### HashMap.slice([from[, to]])
Returns a new HashMap containing items in the 'from' - 'to' range from the original HashMap. Note that the 'from' and 'to' arguments represent items' positions in the HashMap, not their numeric indices. Returns the removed items as a plain array.

#### HashMap.splice([from[, remove[, item[, ...]]]])
Removes 'remove' items from the HashMap starting at position 'from' (again **not** *index*), optionally inserting new elements at the 'from' position. Numeric indices in the HashMap are not preserved.

#### HashMap.set(key, value), HashMap.get(key[, need]), HashMap.has(key)
Access methods for individual values in the HashMap. If the HashMap.get() method is called with the 'need' argument set to true, a RangeError is thrown for a non-existent key.

#### HashMap.forEach(callback[, thisArg])
Loops through the HashMap, calling 'callback' for every value. The callback is passed the current value, the current key and the HashMap itself as arguments. If 'thisArg' is set, the 'this' variable inside the callback will be set to its value.

#### HashMap.map(callback[, recursive[, thisArg]])
Returns a copy of the HashMap, passing each item in the new copy through 'callback'. If 'recursive' is set to true, each item of the HashMap which is also a HashMap is subjected to the same procedure instead of being passed to the callback as a whole. The callback is passed the current value, the current key and the HashMap itself as arguments. If 'thisArg' is set, the 'this' variable inside the callback will be set to its value.

#### HashMap.walk(callback[, recursive[, thisArg]])
Exactly like HashMap.map(), except the HashMap isn't copied and instead it is processed in-place.

#### HashMap.find(predicate[, thisArg])
Returns the first item from the HashMap for which 'predicate' returns true. The 'predicate' is passed the current value, the current key and the HashMap itself. If 'thisArg' is specified, 'this' inside the 'predicate' is set to that value.

#### HashMap.findKey(predicate[, thisArg])
Returns the key of the first item from the HashMap for which 'predicate' returns true. The 'predicate' is passed the current value, the current key and the HashMap itself. If 'thisArg' is specified, 'this' inside the 'predicate' is set to that value.

#### HashMap.some(predicate[, thisArg])
Returns true if the 'predicate' returns true for at least one item in the HashMap. The 'predicate' is passed the current value, the current key and the HashMap itself. If 'thisArg' is specified, 'this' inside the 'predicate' is set to that value.

#### HashMap.all(predicate[, thisArg])
Returns true if the 'predicate' doesn't return false for any item in the HashMap. The 'predicate' is passed the current value, the current key and the HashMap itself. If 'thisArg' is specified, 'this' inside the 'predicate' is set to that value.

#### HashMap.filter(predicate[, thisArg])
Returns a new HashMap containing only values for which 'predicate' returns a truthy value. If 'thisArg' is specified, 'this' inside the 'predicate' is set to that value.

#### HashMap.exportData()
Exports data from the HashMap as a plain object (or a plain array if the HashMap is a list). Works recursively: if an item in the HashMap is itself a HashMap, it is exported as well.

#### HashMap.getKeys(), HashMap.getValues()
Returns the keys or values as a plain array. Note that a slice()'d copy of the respective internal array is returned rather than the array itself; this is to prevent accidentally breaking the HashMap's internal consistency.

### Utils.Url
The Url class provides some common facilities to work with URLs. It makes it easy to construct URLs, alter query string parameters and compare differences between URLs. Here's what it can do:

#### Url([src]) constructor
Creates a new Url object. If 'src' is null, undefined or an empty string, the Url resolves to the current URL, otherwise resolves relatively to the current URL. For example, if you pass in only a path starting with a leading slash, the resulting URL will be relative to the current origin.

#### Url.from(src)
The static method Url.from() is basically a wrapper for the constructor which allows for nicer method chaining.

#### Url.fromCurrent()
The static method Url.fromCurrent() returns a new Url instance representing the current URL.

#### Url.getDirName(path)
The static method Url.getDirName() strips the trailing component of the path - everything up to, but not including, the last slash in the given path.

#### Url.getRelativePath(from, to)
Static method. Constructs a relative path leading from the 'from' path to the 'to' path. For example:
```js
Url.getRelativePath('/path/to/some/file.json', '/path/to/another/file.xml'); // '../another/file.xml'
```

#### Url.buildQuery(data[, pairs])
Static method which constructs a query string without the leading '?' from the passed data. Supports nested objects and arrays, or a plain array containing `{name: ..., value: ...}` objects if 'pairs' is set to true.

#### Url.parseQuery(query)
This static method parses a query string and returns the data as a plain object. Supports nested objects and arrays and converts basic numeric values to integers or floats (if a decimal part is present).

#### Url.getProtocol(), Url.getUsername(), Url.getPassword(), Url.getHostname(), Url.getPort(), Url.getPath(), Url.getQuery(), Url.getHash()
Getters for basic URL parts. Pretty straightforward.

#### Url.setProtocol(protocol), Url.setUsername(username), Url.setPassword(password), Url.setHostname(hostname), Url.setPort(port), Url.setPath(path), Url.setQuery(query), Url.setHash(hash)
Setters for basic URL parts. Also quite self-explanatory.

#### Url.getParam(name), Url.hasParam(name), Url.setParam(name, value), Url.removeParam(name), Url.addParams(params), Url.setParams(params)
Basic methods for query string manipulation.

#### Url.getAuthority()
Returns the root part of the URL: [&lt;username&gt;[:&lt;password&gt;]@]host[:port].

#### Url.toAbsolute()
Returns the full absolute URL as a string.

#### Url.toLocal()
Returns the local part of the URL: path[?query][#hash]

#### Url.toRelative(to)
Returns a relative representation of the given URL to the 'to' argument. Examples:
```js
var url = new Url('http://google.com/search?q=NetteJS+rocks#results');
url.toRelative('http://google.com'); // '/search?q=NetteJS+rocks#results'
url.toRelative('http://facebook.com'); // '//google.com/search?q=NetteJS+rocks#results'
url.toRelative('https://google.com'); // 'http://google.com/search?q=NetteJS+rocks#results'
url.toRelative('http://google.com/search'); // '?q=NetteJS+rocks#results'
```

#### Url.toString()
Returns Url.toAbsolute()

#### Url.isLocal()
Returns true if the given URL is within the same origin as the current URL (meaning it has the same protocol, username / password, hostname and port).

#### Url.compare(to)
Returns a bitmask representing parts of the given URL that differ from 'to'. The 'to' URL is first resolved from whatever is given into a fully qualified URL using the same process the Url constructor does. The constants from which this bitmask is created are:
```js
Url.PART.PROTOCOL = 128
Url.PART.USERNAME = 64
Url.PART.PASSWORD = 32
Url.PART.HOSTNAME = 16
Url.PART.PORT = 8
Url.PART.PATH = 4
Url.PART.QUERY = 2
Url.PART.HASH = 1
```
That means, for example, that any value returned by Url.compare() that is less than 8 represents a local part change.


### Utils.Strings
The Utils.Strings class can do some magic on strings.

#### Strings.toString(value)
Converts value to a primitive string.

#### Strings.sprintf(format, arg[, ...]), Strings.vsprintf(format, args)
Simple string formatters. The first argument is the format string; the arguments are either passed inline in the case of Strings.sprintf(), or as an array with Strings.vsprintf(). It really works similarly to PHP's sprintf() and vsprintf() functions, though a little limited. Supported format modifiers are:
 - **`%s`**: insert as a string
 - **`%i`**, **`%d`**: insert as an integer
 - **`%f`**: insert as a float; optionally a precision can be specified using '%.*N*f', where *N* is the number of decimal digits
 - **`%a`**: insert a plain array, separating elements by `', '`; you can specify different separators using `%[x:y]a`, which would place 'x' between any items except the last two, which would be separated by 'y' - for example [1, 2, 3, 4] formatted with `%[, : and ]a`, would result in '1, 2, 3 and 4'.

You can also use numbered arguments, again similarly to PHP: simply follow the '%' symbol with a number, then the '$' sign and then the rest of the format modifier, for example `%2$d` or `%4$.3f`.

#### Strings.webalize(str[, chars[, ws]])
Replaces all unsafe characters with '-'. Additional allowed characters may optionally be specified using the 'chars' argument. If 'ws' is set to true, all sequences of whitespace characters are first replaced with a '_' character. Leading and trailing '-' and '_' characters are trimmed from the resulting string.

#### Strings.escapeRegex(str)
Escapes all characters with special meaning inside regular expressions by prefixing them with a backslash.

#### Strings.escapeHtml(str)
Replaces all '&lt;', '&gt;' and '&amp;' characters as well as all single and double quotes with their respective HTML entities.

#### Strings.split(str, re[, offsetCapture[, noEmpty[, delimCapture]]])
Attempts to mimic PHP's preg_split(). Native JavaScript String.split() function can capture neither the offset nor the delimiters and filtering empty matches must be done manually as well. This function bridges that gap. The 'offsetCapture', 'noEmpty' and 'delimCapture' arguments are all booleans defaulting to false. 're' can either be a RegExp object or a string which will be internally converted to one. The behaviour of the flags is this:
 - With 'offsetCapture' set to true the returned array contains arrays of [match, offset] instead of just the match.
 - With 'noEmpty' set to true, any zero-length or whitespace-only matches (including delimiters when delimCapture is true) are omitted from the result array.
 - With 'delimCapture' the matched delimiters are kept in the result array.

#### Strings.trim(str[, chars]), Strings.trimLeft(str[, chars]), Strings.trimRight(str[, chars])
Strips all the specified characters (or all whitespace characters if 'chars' isn't specified) from both ends, the start and the end of the string, respectively.

#### Strings.firstUpper(str)
Returns the string with the first character converted to uppercase.

#### Strings.compare(a, b[, len])
Compares the first 'len' characters of the strings 'a' and 'b' and returns true if they're the same, case insensitive. If 'len' is omitted, the shorter string's length is used instead.

#### Strings.contains(haystack, needle)
Returns true if 'needle' is contained within 'haystack'.

#### Strings.isNumeric()
Returns true if string is numeric, ie. it can be converted to a number using parseInt, parseFloat or `* 1`.

#### Strings.nl2br(str[, collapse])
Converts all newlines in 'str' to '&lt;br /&gt;' tags. If 'collapse' is true, multiple newlines in a sequence are converted into a single '&lt;br /&gt;'.

#### Strings.random([len[, chars]])
Generates a random string. The default length is 8 and the default character list is 'a-z0-9'.