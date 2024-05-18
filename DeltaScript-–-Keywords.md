This is a list of all of the keywords in _DeltaScript_ and their uses.

### Control flow

* `if` - precedes a condition in an if statement
* `else`
  1. marks the beginning of an `else if` branch in an if statement
  2. precedes the body of an `else` branch at the end of an if statement
* `while` - precedes the loop condition in a while loop or a do while loop
* `do` - precedes the loop body in a do while loop
* `for` - marks the start of...
  1. a for loop
  2. an enhanced for loop i.e. an iterator loop
* `in` - separates the element declaration and the collection in an enhanced for loop
* `return`
  1. precedes an expression to be evaluated and returned as the result of a function
  2. marks the exit point of a function that returns nothing

### Type

* `bool` - the boolean type; represents the [truth values](https://en.wikipedia.org/wiki/Truth_value) `true` and `false`
* `int` - the integer type; represents a 32-bit signed integer
* `float` - the floating-point number type; actually represents a [DOUBLE-PRECISION floating-point number](https://en.wikipedia.org/wiki/Double-precision_floating-point_format) internally
* `char` - the character type; represents a single [ASCII](https://en.wikipedia.org/wiki/ASCII) character
* `string` - the string type; represents a sequence of characters
* `color` - the color type; represents a 32-bit RGBA color with 8 bits allocated per color channel R, G, B and A (alpha/opacity)
* `image` - the image type; represents an extension of the Java [`BufferedImage`](https://docs.oracle.com/javase/8/docs/api/java/awt/image/BufferedImage.html) class

### Global functions - avoid using these as names of helper functions
* `rgb` - RGB color constructor with A set to `0xff` / `255`
* `rgba` - RGBA color constructor
* `abs` - absolute value function
* `min` - minimum function
* `max` - maximum function
* `clamp` - [clamp](https://en.wikipedia.org/wiki/Clamping_(graphics)) function
* `rand` - random function
* `prob` - probability function
* `flip_coin` - 50% probability function
* `from` - image from file path function
* `blank` - blank image of bounds function
* `tex_col_repl` - texture color replace function
* `gen_lookup` - generate lookup function

### Miscellaneous

* `final` / `~` - declaration prefix to mark a variable as immutable
* `new` - keyword to instantiate empty data structures
* `.call` - call a function pointer that is represented by an expression to the left of `.call`