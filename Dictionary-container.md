### Creating a new instance

### Attributes

| Attribute                 | Description                                                    |
|---------------------------|----------------------------------------------------------------|
| size_t length             | Number of entries in dictionary                                |
| [entry] * begin           | Pointer to first entry in dictionary                           |
| [entry] * end             | Pointer to the next available entry                            |
| int (*cmp) ([key_t], [key_t]) | Pointer to function that compares two keys, returns 0 if equals |

### Methods

`[name] * constructor (int (*cmp)([key_t], [key_t]))`

Creates a new dictionary, instances of [name].

Parameters:
* int (*cmp)([key_t], [key_t]), Pointer to function that compares two keys and returns 0 if they are equal

Returns:
* Pointer to new dictionary

***
`[entry] * set ([name] * self, [key_t] key, value_t value)`

Sets the value of an entry, if there is no entry with that key, a new one is created.

Parameters:
* [name] * self, a pointer to itself
* [key_t] key, key value of entry
* [value_t] value, value of entry

Returns:
* Pointer to first entry in dictionary, returning NULL signals a fatal error

***
`[value_t] get ([name] * self, [key_t] key)`;

Returns the value associated with key

Parameters:
* [name] * self, a pointer to itself
* [key_t] key, key of entry

Return:
* Value associated with ke

***
`value_t pop ([name] * self, [key_t] key)`

Pops entry associated with key

Parameters:
* [name] * self, a pointer to itself
* [key_t] key, key of entry to be pop-ed

Return:
* Value associated with key

***
`int index ([name] * self, [key_t] key)`

Returns position of entry with key.

Parameters:
* [name] * self, a pointer to itself
* [key_t] key, key of entry to look for

Return:
* Position of entry with key

***
`[entry] popindex ([name] * self, int index)`

Pops entry at position index.

Parameters:
* [name] * self, a pointer to itself
* int index, position of entry to be pop-ed

Returns:
* Entry pop-ed

***
`[entry] * clear ([name] * self)

Deletes all entries in dictionary

Parameters:
* [name] * self, a pointer to itself

Returns:
* Pointer to first available entry

***
`[name] * copy ([name] * self)`

Returns a copy of dictionary.

Parameters:
* [name] * self, a pointer to itself

Return:
* Pointer to new dictionary

***
`[entry] * update ([name] * self, [name] * other)`

Updates value of entries from other dictionary, if other contains an entry that is not present in self, a new entry is created. 

Parameters:
* [name] * self, a pointer to itself
* [name] * other, a pointer to other dictionary of class [name]

Returns:
* A pointer to first entry in self

***
`void protect ([name] * self)`

Protects vector from being manipulated by other threads. 

Parameters:
* [name] * self, a pointer to self

Return:
* None

***
`void release ([name] * self)`

Release vector, so it can be manipulated by other thread. 

Parameters:
* [name] * self, a pointer to self

Return:
* None

***
`void destroy ([name] * self)`

Deletes elements in vector and then deletes itself. Please note that this method doesn't free elements allocated by the programmer.

Parameters:
* [name] * self, a pointer to itself

Return:
* None