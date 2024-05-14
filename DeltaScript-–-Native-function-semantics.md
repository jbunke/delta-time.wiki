### Type signatures
```c#
(type "scope").property_name -> type                                                 // property
(type "scope").func_name(type(s) and ID(s) of valid arguments) -> return type        // scoped function; has return value
(type "scope").func_name(type(s) and ID(s) of valid arguments);                      // scoped function; void return
func_name(type(s) and ID(s) of valid arguments) -> return type                       // global function; has return value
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
1) (T<> scope).add(T element, int i);                // add element to list at index i
2) (D<T> scope).add(T element);                      // generic add element to collection
```
**Behaviour:**

1. `element` is added to the list `scope` at the index `i`.
2. `element` is added to the growable collection `scope`. If `scope` is a list, `element` is appended to end of the list.

**Constraints:**

1. `i >= 0 && i <= scope.size()`

### Remove from collection - `scope.remove()`
```js
1) (T<> scope).remove(int i);
```
**Behaviour:**

1. The element in the list `scope` at index `i` will be removed from the list.

**Constraints:**

1. `i >= 0 && i < scope.size()`

### Define map / dictionary entry - `scope.define()`
```js
1) ({T:U} scope).define(T k, U v);
```
**Behaviour:**

1. A new mapping is created in the map `scope` that maps the key `k` to `v`. If an entry with the same key already existed, its value is overridden with `v`.

### Draw image on canvas - `scope.draw()`
```js
1) (image scope).draw(image img, int x, int y);
```
**Behaviour:**

1. Draws the image `img` onto the image `scope` with the top-left corner of `img` at the coordinate `x`,`y`.

### Set single pixel - `scope.dot()`
```js
1) (image scope).dot(color c, int x, int y);
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Draw line - `scope.line()`
```js
1) (image scope).line(color c, float breadth, int x1, int y1, int x2, int y2);
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Fill rectangle - `scope.fill()`
```js
1) (image scope).fill(color c, int x, int y, int width, int height);
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Data structure contains element - `scope.has()`
```js
1) (C<T> scope).has(T element) -> bool               // collection contains element
2) ({T:U} scope).has(T key) -> bool                  // map contains key
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Look up in map / dictionary - `scope.lookup()`
```js
1) ({T:U} scope).lookup(T key) -> U
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Get set of map / dictionary keys - `scope.keys()`
```js
1) ({T:U} scope).keys()
```
**Behaviour:**

1. here

### Image subsection - `scope.section()`
```js
1) (image scope).section(int x, int y, int width, int height) -> image
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Get color at pixel coordinate - `scope.pixel()`
```js
1) (image scope).pixel(int x, int y) -> color
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Character at index - `scope.at()`
```js
1) (string scope).at(int i) -> char
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Substring - `scope.sub()`
```js
1) (string scope).sub(int beg, int endEx) -> string
```
**Behaviour:**

1. here

**Constraints:**

1. here

## Global functions
Global functions take the form `func(args)`, where `func` is the name of the global function and `args` are its arguments.

### Define color from RGB values - `rgb()`
```js
1) rgb(int r, int g, int b) -> color
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Define color from RGBA values - `rgba()`
```js
1) rgba(int r, int g, int b, int a) -> color
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Absolute value / magnitude - `abs()`
```js
1) abs(N num) -> N
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Minimum and maximum - `min()`, `max()`
```js
1) min(N a, N b) -> N                                // minimum of two numbers
2) min(C<N> collection) -> N                         // minimum of collection
```
**Behaviour:**

1. `min()` returns the minimum of `a` and `b`.
2. `min()` returns the minimum i.e. lowest signed numerical element in the collection

`max()` follows via analogy.

### Clamp / bounding - `clamp()`
```js
1) clamp(N min, N v, N max) -> N
```
**Behaviour:**

1. if `v` < `min`, `clamp()` returns `min`. If `v` > `max`, `clamp()` returns `max`. Otherwise, `clamp()` returns `v`.

### Random - `rand()`
```js
1) rand() -> float
2) rand(N min, N maxEx) -> N
```
**Behaviour:**

1. Returns a random floating-point number `0.0 <= r < 1.0`
2. Returns a random value ranging from `min` (inclusive) to `maxEx` (exclusive). For example `rand(2, 6)` can return `2`, `3`, `4` or `5`.

### Probability - `prob()`
```js
1) prob(float p) -> bool
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Flip coin i.e. 50% probability - `flip_coin()`
```js
1) flip_coin() -> bool
2. flip_coin(T t, T f) -> T
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Image from file path - `from()`
```js
1) from(string path) -> image
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Blank image of set bounds - `blank()`
```js
1) blank(int width, int height) -> image
```
**Behaviour:**

1. here

**Constraints:**

1. here

### Texture color replace - `tex_col_repl()`
```js
1) tex_col_repl(image texture, image lookup, image replace) -> image
```
**Behaviour:**

1. Returns an `image` of the same dimensions as `texture` that consists of `texture`'s non-transparent pixels having had their color replaced. Every non-transparent pixel in `lookup` should have a unique color. Every pixel color in `texture` should then map to a pixel coordinate in `lookup`. `replace` should be of the same dimensions as `lookup`. Thus, the color replacement in `texture` first finds the coordinate of the color that has been detected in `lookup`, and samples the color at that same coordinate in `replace` for the replacement.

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