NetteJS includes a small set of utility classes to simplify some repeated tasks.

### Utils.HashMap
The HashMap class provides a functionality similar to PHP arrays. Regular JavaScript arrays can only have numeric indices and JavaScript objects which are often used in place of associative arrays don't guarantee the properties to stay in the same order you set them. Enter HashMap.

#### HashMap([src]) constructor
Creates a new HashMap. The optional 'src' argument may either be an array, a plain object or another HashMap. If a 'src' argument is passed, a shallow copy is imported, meaning any objects within the 'src' argument are shared between the new HashMap and the original 'src' object.

#### HashMap.from(data[, keys])
If only a single argument is present, it is the equivalent of creating a new HashMap instance with the same argument. If the second argument is present, it must be a plain array. The new HashMap is then combined using the second argument as keys and the first argument as a source for values; only values with corresponding keys in the 'keys' array are inserted into the new HashMap and only if they are not undefined. Examples:

```js
var keys = ['a', 'b', 'c', 'd', 'e'],
    data = new Array(10);

data[2] = 'foo';
data[4] = 'bar';
data[8] = 'baz';
HashMap.from(data, keys); // will contain 'c' => 'foo', 'e' => 'bar' and have a length of 2
                          // (corresponding values for 'a', 'b' and 'd' were undefined and
                          // there were no keys for indices 5 through 9 in 'data')

data = {a: 'foo', e: 'baz', dummy: 'yum', b: 'bar'};
HashMap.from(data, keys); // will contain 'a' => 'foo', 'b' => 'bar' and 'e' => 'baz';
                          // 'dummy' was excluded because the key wasn't present in 'keys'
```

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
Returns a new HashMap containing items in the 'from' - 'to' range from the original HashMap. Note that the 'from' and 'to' arguments represent items' positions in the HashMap, not their numeric indices.

#### HashMap.splice([from[, remove[, item[, ...]]]])
Removes 'remove' items from the HashMap starting at position 'from' (again **not** *index*), optionally inserting new elements at the 'from' position. Numeric indices in the HashMap are not preserved. Returns the removed items as a plain array.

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
Returns the key of the first item from the HashMap for which 'predicate' returns true. 'predicate' is passed the current value, the current key and the HashMap itself. If 'thisArg' is specified, 'this' inside 'predicate' is set to that value.

#### HashMap.some(predicate[, thisArg])
Returns true if 'predicate' returns true for at least one item in the HashMap. 'predicate' is passed the current value, the current key and the HashMap itself. If 'thisArg' is specified, 'this' inside 'predicate' is set to that value.

#### HashMap.all(predicate[, thisArg])
Returns true if 'predicate' doesn't return false for any item in the HashMap. 'predicate' is passed the current value, the current key and the HashMap itself. If 'thisArg' is specified, 'this' inside 'predicate' is set to that value.

#### HashMap.filter(predicate[, thisArg])
Returns a new HashMap containing only values for which 'predicate' returns a truthy value. If 'thisArg' is specified, 'this' inside 'predicate' is set to that value.

#### HashMap.exportData()
Exports data from the HashMap as a plain object (or a plain array if the HashMap is a list). Works recursively: if an item in the HashMap is itself a HashMap, it is exported as well.

#### HashMap.getKeys(), HashMap.getValues()
Returns the keys or values as a plain array. Note that a slice()'d copy of the respective internal array is returned rather than the array itself; this is to prevent accidentally breaking the HashMap's internal consistency.

[[Home]] | [[HashMap|Utils#utilshashmap]] | [[Strings|Utils#utilsstrings]]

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


### Utils.DateTime
Working with the native JavaScript Date object sucks. Outputting a formatted date is a nightmare and arithmetic operations with the Date object are even worse. The Utils.DateTime class aims to make your life a *lot* easier in that department.

#### DateTime([src]) constructor
Creates a new DateTime object. The constructor accepts either a JavaScript Date object, another DateTime object, an UNIX timestamp in milliseconds as a number, an UNIX timestamp in seconds prefixed with the '@' symbol, a string in the `Y-m-d[< |T>H:i[:s[.u]][P]]` format (e.g. `2016-02-05`, `2016-02-05 19:05`, `2016-02-05T19:05:00+01:00`, `2016-02-05 19:05:00.000` etc.) or a string in a format the DateTime.modify() method accepts (see below).

Additionally the method can cope with a JSON-encoded PHP DateTime object, which will present itself as a plain JavaScript object with the keys 'date', 'timezone' and 'timezone_type', but this may be unreliable depending on your PHP settings as the timezone will most likely be represented as a type 3 timezone ('Europe/Prague' etc) and with the exception of 'UTC' JavaScript has no native facilities for resolving this kind of timezone information, resulting in the timezone being lost and the raw date string being interpreted in the user's timezone instead. The safest way of passing a DateTime value from PHP to JavaScript is to pass a UNIX timestamp and displaying the date and time in the user's local timezone.

Note also that JavaScript in general doesn't provide any tools for working with timezones. The JavaScript Date object has methods for getting and setting individual date/time properties either in the user's local timezone or in UTC. The DateTime class is a victim to this as well; if you pass a date/time string to the constructor which includes the timezone information in the '+HH:MM' format, the internal timestamp of the JavaScript Date object will be set correctly (and so, therefore, will be DateTime's), but the timezone offset will be immediately lost and afterwards you'll only be able to work with the Date object in the local timezone or in UTC - and consequentially the same will apply for the DateTime instance which wraps the Date object. Bear that in mind especially when scripting your datetime-local inputs.

Now, let's see the API reference of the DateTime class:

#### DateTime.from(src)
Static wrapper for the DateTime constructor which allows for nicer method chaining.

#### DateTime.now()
Static; returns a new DateTime object set to the current time.

#### DateTime.isDateObject(value)
Static; returns true if the value looks like a JSON-encoded PHP DateTime, ie. it is an object with the keys 'date', 'timezone' and 'timezone_type'.

#### DateTime.isLeapYear(year)
Static; returns true if the given year is a leap year.

#### DateTime.getDaysInMonth(month, year)
Static; returns the number of days in a given month of a given year. Note that the month is 1-based here, unlike the JavaScript Date object's getMonth()/setMonth() methods, meaning that January is 1.

#### DateTime.getLocalTzOffset()
Static; returns the local timezone offset formatted as '+HH:MM'.

#### Date object methods
The DateTime class instances proxy calls to most of the native Date object's methods. The complete list of proxied methods is: `getTime()`, `getDate()`, `getDay()`, `getMonth()`, `getFullYear()`, `getHours()`, `getMinutes()`, `getSeconds()`, `getMilliseconds()`, `getTimezoneOffset()`, `getUTCDate()`, `getUTCDay()`, `getUTCMonth()`, `getUTCFullYear()`, `getUTCHours()`, `getUTCMinutes()`, `getUTCSeconds()`, `getUTCMilliseconds()`, `toDateString()`, `toISOString()`, `toJSON()`, `toLocaleDateString()`, `toLocaleFormat()`, `toLocaleTimeString()`, `toString()`, `toTimeString()`, `toUTCString()`, `setTime()`, `setDate()`, `setMonth()`, `setFullYear()`, `setHours()`, `setMinutes()`, `setSeconds()`, `setMilliseconds()`, `setUTCDate()`, `setUTCMonth()`, `setUTCFullYear()`, `setUTCHours()`, `setUTCMinutes()`, `setUTCSeconds()`, `setUTCMilliseconds()`. See the [MDN documentation on the Date object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) to learn more about the setters' arguments.

#### DateTime.getTimestamp()
Returns the internal UNIX timestamp of the instance in seconds as a number.

#### DateTime.getDateObject()
Returns the internal Date object of the instance.

#### DateTime.valueOf()
Returns DateTime.getTimestamp(). Useful for comparing two DateTime instances using regular comparison operators since JavaScript calls the valueOf() method automatically.

#### DateTime.modify(str)
Similarly to PHP's DateTime::modify(), this method can alter the internal timestamp of the instance. The argument can either be a DateInterval instance (see below) or a string. The formal syntax of the modification directive is this:
```
[<base-date> [at]] [<base-time>] <relative-offset>*
```
Where:
 - `<base-date>` can be either 'yesterday', 'today', 'now' or 'tomorrow' and sets the base *date* only; 'yesterday' and 'tomorrow' are relative to the *internal* timestamp of the DateTime instance, while 'today' and 'now' both literally mean *now*; the "at" word has no special meaning, it's just visual sugar
 - `<base-time>` can be either 'noon', 'midnight' or a time in the format `HH:MM[:SS] [am|pm]` and sets the base *time*
 - `<relative-offset>` can occur multiple times and consists of an optional sign (+ or -), a number and a unit ('years', 'months', 'weeks', 'days', 'hours', 'minutes', 'seconds'; both singular and plural forms of the units work)

Examples:
```js
var dt = DateTime.from('2016-02-05 20:00:00');
dt.modify('yesterday noon + 3 hours'); // '2016-02-04 15:00:00'
dt.modify('tomorrow at midnight'); // '2016-02-05 00:00:00'
dt.modify('+5 hours -10 minutes +725 seconds'); // '2016-02-05 05:02:05'
dt.modify('now'); // who the hell knows? try looking in your screen corners :P
dt.modify('today at 3:00pm'); // that's 15:00 on the don't-knowth of Don't-care
```

#### DateTime.modifyClone(str)
Clones the DateTime instance, then calls modify() on it and returns the cloned and modified instance.

#### DateTime.format(format, utc)
Returns a formatted date according to the supplied 'format' string. By default the output is in the user's local timezone; by setting the second argument to true you can get the output to be in UTC. To see a list of possible format placeholders, take a look at PHP's [date() function](http://php.net/date) - DateTime.format() supports most of them, except for `W`, `o`, `e`, `I` (uppercase `i`) and `T`.

### Utils.DateInterval
An arbitrary timespan can be expressed as a DateInterval instance. DateInterval instances can be compared, added, subtracted, and of course formatted as a string. The DateTime.modify() method internally utilises the DateInterval class to process the relative portions of the modification string.

#### DateInterval(interval) constructor
The constructor accepts either a number of milliseconds, a string composed of relative time declarations like '2 days' or '-4 hours 5 minutes' or another DateInterval instance.

#### DateInterval.from(interval)
A static wrapper for the DateInterval constructor to allow nicer method chaining.

#### DateInterval.add(interval)
Adds the specified interval to the current value. Accepts the same input as the constructor.

#### DateInterval.subtract(interval)
Subtracts the specified interval to the current value. Accepts the same input as the constructor.

#### DateInterval.isNegative()
Returns true if the interval is negative. Duh.

#### DateInterval.getLength()
Returns the length of the interval in milliseconds.

#### DateInterval.valueOf()
Alias for DateInterval.getLength(), with the added benefit that it allows comparing two DateInterval instances using the standard &lt; and &gt; operators.

#### DateInterval.format(*string* pattern)
#### DateInterval.format(*int* precision)
#### DateInterval.format([*bool* precise])
Formats the interval according to the given argument. If the argument is a number then the interval is formatted automatically up to the given precision with the last value being rounded. If the argument is a boolean or a falsy value, the interval is formatted automatically up to either full precision if the argument is true or up to two fields if the argument is falsy. Lastly, if the argument is a string the interval is formatted according to the formatting string; the following placeholders are available:
- `%y` - years
- `%w` - weeks
- `%m` - months, padded with a leading zero if less than 10
- `%n` - months without padding
- `%d` - days, padded with a leading zero if less than 10
- `%j` - days without padding
- `%H` - hours, padded with a leading zero if less than 10
- `%G` - hours without padding
- `%i` - minutes, padded with a leading zero if less than 10
- `%I` (uppercase `i`) - minutes without padding
- `%s` - seconds, padded with a leading zero if less than 10
- `%S` - seconds without padding
- `%-` - the 'minus' symbol, only if the interval is negative
- `%+` - the sign of the interval ('+' or '-')

Examples:
```js
var interval = new DateInterval('2 weeks 3 days 20 hours 15 minutes');
interval.getLength(); // 1548900000
interval.format(); // '2 weeks and 4 days'
interval.format(true); // '2 weeks, 3 days, 20 hours and 15 minutes'
interval.format(3); // '2 weeks, 3 days and 20 hours'
interval.format('%d'); // '18 days'

// You can use different separators for automatic formatting:
DateInterval.setSeparators(' / ');
interval.format(true); // '2 weeks / 3 days / 20 hours / 15 minutes'
DateInterval.setSeparators(', ', ' & ');
interval.format(true); // '2 weeks, 3 days, 20 hours & 15 minutes'
```

### Utils.Date* localisation
Both the DateTime and DateInterval class can be localised. The DateTime class has the static property 'keywords' with the following structure (translation to Czech provided as an example):
```js
DateTime.keywords = {
    // used by DateTime.format()
    weekdays: {
        abbrev: ['ne', 'po', 'út', 'st', 'čt', 'pá', 'so'],
            full: ['neděle', 'pondělí', 'úterý', 'středa', 'čtvrtek', 'pátek', 'sobota']
    },
    months: {
        abbrev: ['led', 'úno', 'bře', 'dub', 'kvě', 'čer', 'čvc', 'srp', 'zář', 'říj', 'lis', 'pro'],
        full: ['ledna', 'února', 'března', 'dubna', 'května', 'června', 'července', 'srpna', 'září', 'října', 'listopadu', 'prosince']
    },

    // used by DateTime.modify()
    relative: {
        now: 'teď',
        today: 'dnes',
        tomorrow: 'zítra',
        yesterday: 'včera',
        noon: 'poledne',
        midnight: 'o půlnoci',
        at: 'v'
    }
};

DateTime.now().format('l, j. F Y'); // 'úterý, 9. února 2016'
DateTime.now().modify('včera o půlnoci');
```

The DateInterval class has a static method 'setHelpers(helpers)', which accepts a single array with eight elements, each of which is an object containing the properties 'pattern' and 'toString'. The 'pattern' property is a regular expression and the 'toString' property is a function which should return the correct keyword for the given time unit; it is passed the number of units as the first argument which allows you to implement singular / plural switching. An example of how to define the Czech localisation for the DateInterval class:

```js
DateInterval.setHelpers([
    { pattern: /^(?:roky?|let)$/, toString: function(n) { return n === 1 ? 'rok' : (n > 1 && n < 5 ? 'roky' : 'let'); } },
    { pattern: /^měsíc[eů]?$/, toString: function(n) { return n === 1 ? 'měsíc' : (n > 1 && n < 5 ? 'měsíce' : 'měsíců'); } },
    { pattern: /^(?:týden|týdn[yů])$/, toString: function(n) { return n === 1 ? 'týden' : (n > 1 && n < 5 ? 'týdny' : 'týdnů'); } },
    { pattern: /^(?:den|dny|dn[íů])$/, toString: function(n) { return n === 1 ? 'den' : (n > 1 && n < 5 ? 'dny' : 'dní'); } },
    { pattern: /^hodin[ay]?$/, toString: function(n) { return n === 1 ? 'hodina' : (n > 1 && n < 5 ? 'hodiny' : 'hodin'); } },
    { pattern: /^minut[ay]?$/, toString: function(n) { return n === 1 ? 'minuta' : (n > 1 && n < 5 ? 'minuty' : 'minut'); } },
    { pattern: /^(?:vteřin[ay]?|sekund[ay]?)$/, toString: function(n) { return n === 1 ? 'sekunda' : (n > 1 && n < 5 ? 'sekundy' : 'sekund'); } },
    { pattern: /^milisekund[ay]?$/, toString: function(n) { return n === 1 ? 'milisekunda' : (n > 1 && n < 5 ? 'milisekundy' : 'milisekund'); } }
]);

DateInterval.from('3 dny 5 hodin 34 minut 12 sekund').format(); // '3 dny 6 hodin'

// DateTime.modify() now understands the translated values
// in the relative part of the modify directive:
DateTime.now().modify('zítra v poledne + 3 hodiny + 15 minut').format('Y-m-d H:i:s'); // '2016-02-10 15:15:00'
```