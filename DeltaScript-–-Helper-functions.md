_DeltaScript_ allows for the creation of helper functions in scripts to streamline code and/or limit code duplication. This can be is accomplished by abstracting repetitive operations or sections of code away into helper functions so that the computation only has to be detailed once.

## Overview
### Helper functions vs. the head function
All valid DeltaScript files must lead with a nameless head function. This is the entry point for the execution of the script and is the broadest scope. The head function can call helper functions, but helper functions cannot call the head function (hence why it is nameless). 

Example:
```js
(-> string) {
    // this is the head function of a script that takes no parameters and returns a string
    ~ string[] words = ["just", "over", "yonder"];
    string firstLetters = "";

    for (~ string word in words)                    // iterates over elements in words
        if (#|word > 0)                             // checks that word is non-empty
            firstLetters += firstElement(word);     // appends the first letter of word to the string firstLetters
    
    return firstLetters;
}

// this is a helper function called 'firstElement'
firstElement(string s -> char) -> s.at(0)
```

### Structure of helper functions
Helper functions consist of a function name, a signature, which specifies the function's parameters and return type, and a function body.

Examples:
```js
// 'helperA' takes no parameters and returns an integer.
// The integer returned is a random integer in the range [0, 10) i.e. from 0 - 9.
helperA(-> int) -> rand(0, 10)

// 'helperB' takes two parameters (both of type 'string') and returns a string.
// The returned string is the concatenation of parameters 'a' and 'b'.
helperB(string a, string b -> string) -> a + b

// 'helperC' takes a parameter of type 'image' and returns nothing.
// The function draws a red pixel in the top-left corner pixel of the image 'img'
helperC(image img) {
    img.dot(#ff0000, 0, 0);
}
```
Note that `helperA()` and `helperB()` are written in the single expression function shorthand, but could equally be defined with complex function bodies consisting of a single `return` statement. `helperC()` however, while consisting of a single statement, is not solely comprised of a **`return` statement**, so the shorthand syntax cannot be used.

## Helper functions as expressions
We will refer to the following helper functions in subsequent examples:
```js
// a function that reverses a string
reverse(string s -> string) {
    string reversed = "";

    for (~ char c in s)
        reversed = c + reversed;

    return reversed;
}

// a function returns the first and last character of a string
first_and_last(string s -> string) {
    if (#|s <= 2)
        return s;

    return s.at(0) + s.at(#|s - 1);
}

// a function that returns its parameter without modifying it
identity(string s -> string) -> s
```
### Function references and function pointers
A function pointer can be created by appending a helper function name to the function reference operator `::`.

Example:
```js
() {
    // ...
    (string -> string) stringFunc = ::reverse;
    // ...
}
```

### Function types
In the previous example, the variable `stringFunc` was declared with the type declaration `(string -> string)`. This is a function type. Function types are specified by enclosing a function signature - without parameter names or immutability modifiers - in parentheses.

Function types can be combined with data structure types. For example, it is possible to create a list of string to string functions:
```js
() {
    // ...
    (string -> string)<> stringFuncs = < ::reverse, ::first_and_last >;

    stringFuncs.add(::identity);

    for (~ (string -> string) stringFunc in stringFuncs) {
        // do something
    }
    // ...
}
```

## Calling helper functions
### Direct calls
A function can be called directly by citing its name and supplying any arguments demanded by the parameters in the function's signature.

Example:
```js
() {
    // ...
    string reversedName = reverse("Jordan");
    // ...
}
```

### Calling helper functions from function pointers
There is a special scoped function `.call()` which can be called on expressions that are of some function type (i.e. expressions that evaluate to function pointers - usually variables housing function pointers). A function pointer call also requires the supply of any arguments that the function associated with the function pointer being called takes as parameters.

Revisiting the example from the **Function types** section:

```js
() {
    // ...
    (string -> string)<> stringFuncs = < ::reverse, ::first_and_last >;

    stringFuncs.add(::identity);

    for (~ (string -> string) stringFunc in stringFuncs) {
        // function pointer call
        stringFunc.call("The quick brown fox jumps over the lazy dog.");
    }
    // ...
}
```

Further example:

```js
/* This script takes as a parameter a pointer to a function that takes
   two integers and returns an integer, and itself returns an integer. */
((int, int -> int) binary_operator -> int) {
    ~ int operandA = rand(0, 10);
    ~ int operandB = rand(0, 10);

    // function pointer call
    return binary_operator.call(operandA, operandB);
}
```
