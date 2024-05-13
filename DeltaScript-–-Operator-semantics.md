Type signatures of operations will be expressed as follows:
```
type(s) and alias(es) of valid operands -> operation -> evaluation/result type
```
`T` represents a wildcard / generic type.

## Unary operators
Unary operators accept a single operand. Unary operation expressions take the form `op a`, where `op` is the operator and `a` is an expression of a valid type.

### Arithmetic negation (`-a`)
```js
1) int a -> -a -> int
2) float a -> -a -> float
```
[Behaviour](https://en.wikipedia.org/wiki/Additive_inverse)

### Logical negation (`!a`)
```js
1) bool a -> !a -> bool
```
[Behaviour](https://en.wikipedia.org/wiki/Negation)

### Length / size (`#|a`)
```js
1) string a -> #|a -> int          // length of string i.e. number of characters contained
2) T[] a -> #|a -> int             // length of array i.e. allotted number of elements
3) T<> a -> #|a -> int             // size of list i.e. number of elements
4) T{} a -> #|a -> int             // size of set i.e. number of elements
5) {T:T}a -> #|a -> int            // size of map i.e. number of entries
```

## Binary operators
Binary operators accept two operands. Binary operation expressions take the form `a op b`, where `op` is the operator and `a` and `b` are expressions of a valid type.

### Addition / concatenation operator (`a + b`)
```js
```


## The ternary operator / conditional operator (`cond ? t : f`)
```js
1) (bool cond, T t, T f) -> cond ? t : f -> T
```
[Behaviour](https://en.wikipedia.org/wiki/Ternary_conditional_operator)