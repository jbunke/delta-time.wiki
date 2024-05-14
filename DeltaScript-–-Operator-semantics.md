Type signatures of operations will be expressed as follows:
```
type(s) and alias(es) of valid operands -> operation -> evaluation/result type
```
`T` and `U` represents a wildcard / generic type. The use of `U` is for cases where `T` has already been used and `U` is a stand-in for a type that must not necessarily be the same as `T`. Repeated use of `T`, as in the ternary operator, means that each instance of `T` must be the same type.

`N` represents a numeric type i.e. either `int` or `float`.

## Unary operators
Unary operators accept a single operand. Unary operation expressions take the form `op a`, where `op` is the operator and `a` is an expression of a valid type.

### Arithmetic negation - `-a`
```js
1) int a -> -a -> int
2) float a -> -a -> float
```
[Behaviour](https://en.wikipedia.org/wiki/Additive_inverse)

### Logical negation - `!a`
```js
1) bool a -> !a -> bool
```
[Behaviour](https://en.wikipedia.org/wiki/Negation)

### Length / size - `#|a`
```js
1) string a -> #|a -> int                      // length of string i.e. number of characters contained
2) T[] a -> #|a -> int                         // length of array i.e. allotted number of elements
3) T<> a -> #|a -> int                         // size of list i.e. number of elements
4) T{} a -> #|a -> int                         // size of set i.e. number of elements
5) {T:U} a -> #|a -> int                       // size of map i.e. number of entries
```

## Binary operators
Binary operators accept two operands. Binary operation expressions take the form `a OP b`, where `OP` is the operator and `a` and `b` are expressions of a valid type.

### Addition / concatenation operator - `a + b`
```js
1) (int a, int b) -> a + b -> int              // addition of integers
2) (N a, N b) -> a + b -> float                // addition with at least one floating-point number operand
3) (string a, string b) -> a + b -> string     // string concatenation
```
[Concatenation](https://en.wikipedia.org/wiki/Concatenation)

### Subtraction operator - `a - b`
```js
1) (int a, int b) -> a - b -> int              // subtraction of integers
2) (N a, N b) -> a - b -> float                // subtraction with at least one floating-point number operand
```

### Multiplicative operators - `a * b`, `a / b`, `a % b`
```js
1) (int a, int b) -> a OP b -> int             // operation of integers
2) (N a, N b) -> a OP b -> float               // operation with at least one floating-point number operand
```
Division operations in case 1 will truncate any remainder and evaluate to the integer quotient.

Attempting to divide or mod by zero (`0`, `0.0`, `0f`, etc.) will trigger a divide by zero runtime error and suspend script execution.

[Modulo behaviour (`%`)](https://en.wikipedia.org/wiki/Modulo)

### Exponentiation operator - `a ^ b`
```js
1) (N a, N b) -> a - b -> float
```
[Behaviour](https://en.wikipedia.org/wiki/Exponentiation)

### Equality operators - `a == b`, `a != b`
```js
1) (T a, T b) -> a OP b -> bool
```
Unlike many programming languages, where the equality operator only exhibits the conventionally expected behaviour for primitive types, _DeltaScript_ allows for meaningful equality checking of all types, including data structures and functions.

Two ordered collections (arrays `[]` and lists `<>`) are equal [iff](https://en.wikipedia.org/wiki/If_and_only_if) they are of the same type and contain all of the same elements at the same indices.

Two sets are equal iff they contain all the same elements.

Two maps / dictionaries are equal iff they contain all the same entries i.e. key-value pairs.

Two function expressions are equal iff they reference the same helper function in the script.

`a != b` is the complement of `a == b`, and can be thought of as `(a == b) == false`.

### Comparison operators - `a > b`, `a >= b`, `a < b`, `a <= b`
```js
1) (N a, N b) -> a OP b -> bool
```
[Behaviour](https://en.wikipedia.org/wiki/Inequality_(mathematics))

### Logical operators - `a && b`, `a || b`
```js
1) (bool a, bool b) -> a OP b -> bool
```
[AND (`&&`)](https://en.wikipedia.org/wiki/Logical_conjunction)

[OR (`||`)](https://en.wikipedia.org/wiki/Logical_disjunction)

### Assignment shorthand
The binary operators `+`, `-`, `*`, `/`, `%`, `||` and `&&` have assignment shorthand versions. These, respectively, are `+=`, `-=`, `*=`, `/=`, `%=`, `|=` and `&=`. For example, the following statements are semantically identical:
```js
a += 7;
```
```js
a = a + 7;
```
The same semantics and type constraints apply to these shorthand notation equivalents. 

## Ternary conditional operator - `cond ? t : f`
```js
1) (bool cond, T t, T f) -> cond ? t : f -> T
```
[Behaviour](https://en.wikipedia.org/wiki/Ternary_conditional_operator)