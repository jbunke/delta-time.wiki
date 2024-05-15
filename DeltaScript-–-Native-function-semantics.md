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
Properties are considered inherent, immutable qualities of their scopes. This is reflected in the syntax by not being followed by opening and closing parentheses, as would be the case for functions with no arguments.

### RGBA color channel - `scope.red`, `scope.green`, `scope.blue`, `scope.alpha`, `scope.r`, `scope.g`, `scope.b`, `scope.a`
```js
(color scope).red -> int
```
**Behaviour:**

Returns the 8-bit value of the R, G, B or A channel of the color `scope`. This value will range from 0 to 255.

**Notes:**

* The one-letter variants are merely syntactical shorthand equivalents of the full property names and can be used interchangeably
* `scope.red` is used in the type signature as an example, but all RGBA color channels follow the same syntax and semantics

### Image bounds - `scope.width`, `scope.height`, `scope.w`, `scope.h`
```js
(image scope).width -> int
```
**Behaviour:**

Returns the width or height of the image `scope` in pixels.

**Notes:**

* The one-letter variants are merely syntactical shorthand equivalents of the full property names and can be used interchangeably
* `scope.width` is used in the type signature as an example, but `scope.height` follows the same syntax and semantics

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
(T<> scope).remove(int i);
```
**Behaviour:**

The element in the list `scope` at index `i` will be removed from the list.

**Constraints:**

`i >= 0 && i < scope.size()`

### Define map / dictionary entry - `scope.define()`
```js
({T:U} scope).define(T k, U v);
```
**Behaviour:**

A new mapping is created in the map `scope` that maps the key `k` to `v`. If an entry with the same key already existed, its value is overridden with `v`.

### Draw image on canvas - `scope.draw()`
```js
(image scope).draw(image img, int x, int y);
```
**Behaviour:**

Draws the image `img` onto the image `scope` with the top-left corner of `img` at the coordinate `x`,`y`.

### Set single pixel - `scope.dot()`
```js
(image scope).dot(color c, int x, int y);
```
**Behaviour:**

TODO

**Constraints:**

TODO

### Draw line - `scope.line()`
```js
(image scope).line(color c, float breadth, int x1, int y1, int x2, int y2);
```
**Behaviour:**

TODO

**Constraints:**

TODO

### Fill rectangle - `scope.fill()`
```js
(image scope).fill(color c, int x, int y, int width, int height);
```
**Behaviour:**

TODO

**Constraints:**

TODO

### Data structure contains element - `scope.has()`
```js
1) (C<T> scope).has(T element) -> bool               // collection contains element
2) ({T:U} scope).has(T key) -> bool                  // map contains key
```
**Behaviour:**

1. TODO

### Look up in map / dictionary - `scope.lookup()`
```js
({T:U} scope).lookup(T key) -> U
```
**Behaviour:**

TODO

**Constraints:**

`scope.has(key)`

### Get set of map / dictionary keys - `scope.keys()`
```js
({T:U} scope).keys() -> T{}
```
**Behaviour:**

TODO

### Image subsection - `scope.section()`
```js
(image scope).section(int x, int y, int width, int height) -> image
```
**Behaviour:**

TODO

**Constraints:**

TODO

### Get color at pixel coordinate - `scope.pixel()`
```js
(image scope).pixel(int x, int y) -> color
```
**Behaviour:**

TODO

**Constraints:**

TODO

### Character at index - `scope.at()`
```js
(string scope).at(int i) -> char
```
**Behaviour:**

TODO

**Constraints:**

TODO

### Substring - `scope.sub()`
```js
(string scope).sub(int beg, int endEx) -> string
```
**Behaviour:**

TODO

**Constraints:**

TODO

## Global functions
Global functions take the form `func(args)`, where `func` is the name of the global function and `args` are its arguments.

### Define color from RGB values - `rgb()`
```js
rgb(int r, int g, int b) -> color
```
**Behaviour:**

TODO

**Constraints:**

TODO

### Define color from RGBA values - `rgba()`
```js
rgba(int r, int g, int b, int a) -> color
```
**Behaviour:**

TODO

**Constraints:**

TODO

### Absolute value / magnitude - `abs()`
```js
abs(N num) -> N
```
**Behaviour:**

TODO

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
clamp(N min, N v, N max) -> N
```
**Behaviour:**

if `v` < `min`, `clamp()` returns `min`. If `v` > `max`, `clamp()` returns `max`. Otherwise, `clamp()` returns `v`.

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
prob(float p) -> bool
```
**Behaviour:**

TODO

**Constraints:**

TODO

### Flip coin i.e. 50% probability - `flip_coin()`
```js
1) flip_coin() -> bool
2) flip_coin(T t, T f) -> T
```
**Behaviour:**

1. TODO

### Image from file path - `from()`
```js
from(string path) -> image
```
**Behaviour:**

TODO

**Constraints:**

`path` must be a valid absolute file path that corresponds with a static raster image file format (PNG, JPEG, etc.)

### Blank image of set bounds - `blank()`
```js
blank(int width, int height) -> image
```
**Behaviour:**

TODO

**Constraints:**

`width > 0 && height > 0`

### Texture color replace - `tex_col_repl()`
```js
tex_col_repl(image texture, image lookup, image replace) -> image
```
**Behaviour:**

Returns an `image` of the same dimensions as `texture` that consists of `texture`'s non-transparent pixels having had their color replaced. Every non-transparent pixel in `lookup` should have a unique color. Every pixel color in `texture` should then map to a pixel coordinate in `lookup`. `replace` should be of the same dimensions as `lookup`. Thus, the color replacement in `texture` first finds the coordinate of the color that has been detected in `lookup`, and samples the color at that same coordinate in `replace` for the replacement. You can find the replacement algorithm [here](https://github.com/jbunke/delta-time/blob/master/sprite/src/com/jordanbunke/delta_time/sprite/TextureColorReplace.java).

**Constraints:**

`lookup.width == replace.width && lookup.height == replace.height`

### Generate lookup texture - `gen_lookup()`
```js
gen_lookup(image texture, bool vertical) -> image
```
**Behaviour:**

TODO. You can find the lookup generation algorithm [here](https://github.com/jbunke/delta-time/blob/master/sprite/src/com/jordanbunke/delta_time/sprite/TextureColorReplace.java).