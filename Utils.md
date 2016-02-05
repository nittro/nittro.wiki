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
Removes the first element from the HashMap and returns its value. Returns null if the HashMap is empty.

#### HashMap.unshift(value[, ...])
Inserts all the arguments at the beginning of the HashMap, shifting the numeric keys of later items.

#### HashMap.slice([from[, to]])
Returns a new HashMap containing items in the 'from' - 'to' range from the original HashMap. Note that the 'from' and 'to' arguments represent items' positions in the HashMap, not their numeric indices.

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