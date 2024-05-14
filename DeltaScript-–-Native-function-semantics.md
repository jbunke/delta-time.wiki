### Type signatures
```c#
(type "scope").property_name -> type                                                          // property
(type "scope").func_name(type(s) and ID(s) of valid arguments) -> return type                 // scoped function; has return value
(type "scope").func_name(type(s) and ID(s) of valid arguments);                               // scoped function; void return
func_name(type(s) and ID(s) of valid arguments) -> return type                                // global function; has return value
func_name(type(s) and ID(s) of valid arguments);                                              // global function; void return
```
### Wildcards
* `T` and `U` represents a wildcard / generic type. The use of `U` is for cases where `T` has already been used and `U` is a stand-in for a type that must not necessarily be the same as `T`. Repeated use of `T`, as in `scope.add()`, means that each instance of `T` must be the same type.
* `N` represents a numeric type i.e. either `int` or `float`
* `C<T>` represents a collection type: any of array `T[]`, list `T<>` or set `T{}` where `T` represents the type of the collection's elements
  * `O<T>` represents an ORDERED collection type; so the same scope as `C<T>` but excluding sets (`T{}`)
  * `D<T>` represents a DYNAMIC collection type that can grow and shrink; so the same scope as `C<T>` but excluding arrays (`T[]`)

## Properties
Here

## Scoped functions
Like properties, scoped functions are called on expressions of certain types. They take the form `scope.func(args)`, where `scope` is the expression they are called on, `func` is the name of the scoped function, and `args` are its arguments.

### Add to collection -`scope.add()`
```js
1) (T<> scope).add(T element, int i);                        // add element to list at index i
2) (D<T> scope).add(T element);                              // generic add element to collection
```
**Behaviour:**

1. `element` is added to the list `scope` at the index `i`.
2. `element` is added to the growable collection `scope`. If `scope` is a list, `element` is appended to end of the list.

**Constraints:**

1. `i >= 0 && i <= scope.size()`

### Remove from collection - `scope.remove()`
```js
1) here
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Define map / dictionary entry - `scope.define()`
```js
1) here
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Draw image on canvas - `scope.draw()`
```js
1) here
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Set single pixel - `scope.dot()`
```js
1) here
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Draw line - `scope.line()`
```js
1) here
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Fill rectangle - `scope.fill()`
```js
1) here
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Collection has element - `scope.has()`
```js
1) here
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Look up in map / dictionary - `scope.lookup()`
```js
1) here
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Get set of map / dictionary keys - `scope.keys()`
```js
1) here
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Image subsection - `scope.section()`
```js
1) here
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Get color at pixel coordinate - `scope.pixel()`
```js
1) here
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Character at index - `scope.at()`
```js
1) here
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Substring - `scope.sub()`
```js
1) here
```
**Behaviour:**

1. here

**Constraints:**

1. here

## Global functions
Global functions take the form `func(args)`, where `func` is the name of the global function and `args` are its arguments.

### Define color from RGB values - `rgb()`
```js
1) here
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Define color from RGBA values - `rgba()`
```js
1) here
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Absolute value / magnitude - `abs()`
```js
1) here
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Minimum and maximum - `min()`, `max()`
```js
1) here
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Clamp / bounding - `clamp()`
```js
1) here
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Random - `rand()`
```js
1) here
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Probability - `prob()`
```js
1) here
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Flip coin i.e. 50% probability - `flip_coin()`
```js
1) here
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Image from file path - `from()`
```js
1) here
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Blank image of set bounds - `blank()`
```js
1) here
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Texture color replace - `tex_col_repl()`
```js
1) here
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Generate lookup texture - `gen_lookup()`
```js
1) here
```
**Behaviour:**

1. here

**Constraints:**

1. here