The control flow statements supported by DeltaScript are outlined on this page. You can read more about control flow [here](https://en.wikipedia.org/wiki/Control_flow).

### Return statements
[Return statements](https://en.wikipedia.org/wiki/Return_statement) mark an exit point of a function. There are two kinds of return statements:

1. Void return

The void return statement can occur in functions that do not return a value. They simply consist of the return keyword followed by a semicolon to mark the end of the statement:
```js
return;
```
Consider the following helper function `do_if_tails()` as an example:
```js
do_if_tails() {
    if (flip_coin())
        return;
    else {
        // do something here
    }
}
```
In this example, if `flip_coin()` evaluates to true, which we will arbitrarily treat as heads, then the execution exits the function without reaching the `do something here` block.

2. Expression return

The expression return statement indicates that a function with a particular return type should evaluate its expression and return it as the result of the execution of the function in which it occurs. They take the following form:
```js
// expr is some expression of the same type as the function's declared return type
return expr;
```
Consider the following helper function `sum` as an example:
```js
sum(int a, int b -> int) {
    return a + b;
}
```
The expression `a + b` is an expression of the type `int`, which corresponds with the declared return type of `sum`.

Functions written in the single expression shorthand also implicitly contain expression return statements. For example, the above function `sum` can be also be written the following way and its internal representation in the interpreter will be identical:
```js
sum(int a, int b -> int) -> a + b
```
### If statements
If statements allow for the checking of conditions. They are composed of "branches". A branch consists of a condition, that, if reached and evaluated to true, will trigger the execution of their corresponding code body. Subsequent branches in an if statement are preceded by the keyword `else` to signify that these branches only have their conditions checked if the preceding branch conditions were not met. Optionally, the last branch in an if statement can be followed by an `else` block that is executed if all preceding branches did not have their conditions met.

Branch bodies can consist of a single statement of a series of statements enclosed in curly braces:
```js
// single statement body
if (condition)
    $some_statement();

// single line
if (condition) $some_statement();

// series of statements body
if (condition) {
    // ...
}
```

Example:

```js
// assigns r to a random integer in the range [0, 5) i.e. 0, 1, 2, 3 or 4
~ int r = rand(0, 5);

if (r == 0) {
    // do something here
} else if (r < 3) {
    // do something here
} else {
    // do something here
}
```

## Loops
Loops are repeatable blocks of code. In general, they either have a predetermined number of executions to perform or are defined with a condition expression that must be passed before or after each execution in order for the loop to keep executing. The loop body, like the body of an if statement branch, can consist of a single statement or a block of statements enclosed in curly braces `{ ... }`.

### While loops
While loops execute repeatedly until their condition evaluates to false:
```js
while (condition) {
    // ...
}
```

### Do while loops
A do while loop is like a while loop, but it will always execute at least once. That is because its condition is evaluated **AFTER** the loop's execution, rather than before it. The do while loop takes the following form:
```js
do {
    // ...
} while (condition);
```

### For loops
A for loop consists of a variable initialization, a condition, an incrementation, and a loop body. It is a special case of a while loop where there is a variable to be iterated over by the loop. You can read more about for loops [here](https://en.wikipedia.org/wiki/For_loop).
```js
for (initialization; condition; incrementation) {
    // ...
}

// this would be the equivalent while loop
initialization;

while (condition) {
    // ...
    incrementation;
}
```

Examples:
```js
for (int i = 0; i < 10; i++) {
    // this loop will execute 10 times
}

for (int c = 256, c >= 1; c /= 2) {
    // this loop will execute 9 times
}
```

### Enhanced for loops / for each loops / iteration loops
Enhanced for loops are a special case of a for loop where the goal is to iterate over the elements of a collection data structure (array `T[]`, list `T<>` or set `T{}`).

For some collection `col` with elements of type `T`, an enhanced for loop takes the following form:
```js
for (T element in col) {
    // ...
}

// the element declaration can also be made to be immutable:
for (~ T element in col) { /* ... */ }
```

Notes:

1. Consider that because a set `{}` is an **unordered collection**, the order in which the elements of a set are iterated over is non-deterministic.
2. Consider that the variable reference to the element in the iteration loop is not a reference to the index of the collection itself. For example:
    ```js
    string<> goalscorers = <"Mandzukic", "Gundogan", "Robben">;

    for (string goalscorer in goalscorers) {
        // reassigning this variable does not affect the list goalscorers
        goalscorer = "Coman";
        /*
        This is the symbol table after the assignment:

        string goalscorer : "Coman"
        string<> goalscorers : <"Mandzukic", "Gundogan", "Robben">;
        */
    }
    ```