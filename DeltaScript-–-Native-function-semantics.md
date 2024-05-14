### Type signatures
```
func_name(type(s) and ID(s) of valid arguments) -> evaluation/result type                     // global function; has return value
func_name(type(s) and ID(s) of valid arguments);                                              // global function; void return
(type "scope").func_name(type(s) and ID(s) of valid arguments) -> evaluation/result type      // scoped function; has return value
(type "scope").func_name(type(s) and ID(s) of valid arguments);                               // scoped function; void return
```
### Wildcards
* `T` and `U` represents a wildcard / generic type. The use of `U` is for cases where `T` has already been used and `U` is a stand-in for a type that must not necessarily be the same as `T`. Repeated use of `T`, as in `scope.add()`, means that each instance of `T` must be the same type.
* `N` represents a numeric type i.e. either `int` or `float`.
* `C<T>` represents a collection type: any of array `T[]`, list `T<>` or set `T{}` where `T` represents the type of the collection's elements. `O<T>` represents an ORDERED collection type; so the same scope as `C<T>` but excluding sets (`T{}`).

## Properties
Here

## Scoped functions
Like properties, scoped functions are called on expressions of certain types. They take the form `scope.func(args)`, where `scope` is the expression they are called on, `func` is the name of the scoped function, and `args` are its arguments.

### Add to collection -`scope.add()`
```js
1) (O<T> scope).add(T element, int index);                   // add element to collection at index
2) (C<T> scope).add(T element);                              // generic add element to collection
```