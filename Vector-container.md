### Creating a new instance

### Attributes

| Attribute             | Description                                      |
|-----------------------|--------------------------------------------------|
| size_t length         | Number of elements in vector                     |
| [type] * begin        | Pointer to the first element in vector           |
| [type] * end          | Pointer to the next available position in vector |

### Methods

`[name] * constructor ()`

Creates a new vector container of class [name].

Parameters:
* None

Return:
* A pointer to the new vector

***
`[type] * append  ([name] * self, [type] value)`

Adds a new element to the end of vector

Parameters:
* [name] * self, a pointer to itself
* [type] * value, value append.

Return:
* A pointer to the first element in vector, returning a NULL signals a critical error.

*** 
`[type] pop ([name] * self, int index)`

Pops element at index

Parameters:
* [name] * self, a pointer to itself
* int index, position of element to be pop-ed

Return:
* The element

***
`[type] * clear ([name] * self)`

Deletes all elements vector

Parameters:
* [name] * self, a pointer to itself

Return:
* A pointer to the first available position in vector, returning NULL signals a fatal error

***
`[name] * copy ([name] * self)`

Returns a copy of the vector

Parameters:
* [name] * self, a pointer to itself

Return:
* Pointer to the new vector

***
`int count ([name] * self, [type] element, int (*cmp)([type], [type]))`

Counts the number of appearances of element in vector

Parameters:
* [name] * self, a pointer to self
* [type] element, element to look for
* int (*cmp)([type], [type]), a function that compares two elements, and returns 0 if they are equal

Return:
* Number of appearances of element

***
`[type] * extend ([name] * self, [name] * other)`

Adds all elements of other to the vector

Parameters:
* [name] * self, a pointer to self
* [name] * other, a pointer to other vector of the same class

Returns:
*  pointer to first element in vector, returning NULL signals a fatal error

***
`int index ([name] * self, [type] element, int (*cmp)(type, type))`

Finds position of the first appearance of element

Parameters:
* [name] * self, a pointer to self
* [type] element, element to look for
* int (*cmp)([type], [type]), a function that compares two elements, and returns 0 if they are equal

*** 
`[type] * insert ([name] * self, [type] element, int index)`

Inserts a new element at position index

Parameters:
* [name] * self, a pointer to self
* [type] element, element to insert
* int index, position to insert element

Return:
* Pointer to first element in vector, returning NULL signals a fatal error

***
`[type] * remove ([name] * self, [type] element, int (*cmp)([type], [type]))`

Removes element from vector.

Parameters:
* [name] * self, a pointer to self
* [type] element, element to be removed
* int (*cmp)([type], [type]), pointer to a function that compares two elements and returns 0 if they are equal

Return:
* Pointer to first element in vector, returning NULL signals a fatal error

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

Deletes elements in vector and then deletes itself. Please note that this method do not free elements allocated by the programmer. 

Parameters:
* [name] * self, a pointer to self

Return:
* None

### Memory management