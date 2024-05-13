_DeltaScript_ is an original scripting language designed to be used in _Delta Time_ applications. Scripts are very concise: they consist of a nameless head function that acts as the entry point for script execution and optional named helper functions. I designed _DeltaScript_ with three principles and priorities in mind: 1) **ease of use**, 2) **expressivity**, and 3) **extensibility**.

## Ease of use

Here

### Example
The following script returns a random RGB color.
```js
(-> color) -> rgb(rc(), rc(), rc())
rc(-> int) -> rand(0, 0x100)
```
Its helper function `rc()` returns a random color channel value by calling the native `rand(int min, int maxEx)` function. The values returned by `rc()` range from 0 to 255 (inclusive); every integer in that range has an equal probability of being returned. The head function calls the native `rgb(int r, int g, int b)` function to return an opaque (alpha channel value of 255) RGB color.

The script also makes use of the single-expression function body shorthand syntax. The following functions are equivalent: 
```
f(params? -> return_type) -> expr
```
```
f(params? -> return_type) {
    return expr;
}
```

## Expressivity

Here

### Example

```js
(~ string[] words -> string) {
    ~ string sentence = "";

    for (int i = 0; i < #| words, i++) {
        sentence += words[i];

        sentence += i + 1 < #| words ? " " : ".";
    }

    return sentence;
}
```

## Extensibility

The _DeltaScript_ parser and interpreter facilitate three types of extensions: 1) **types**, 2) **function statements**, and 3) **function expressions**.

The following is an example of an automation script written for [_Stipple Effect_](https://github.com/jbunke/stipple-effect), my pixel art editor. _Stipple Effect_ is built on _Delta Time_ and uses its own extension dialect of _DeltaScript_ to allow for user scripting. The dialect defines the types `project` and `layer`, has numerous native function extensions (calls beginning with `$`).

```js
() {
    $set_side_mask([2, 2, 2, 2, 2, 2, 2, 2]);                                               // 1
    
    ~ project p = $get_project();

    ~ int[]{} sel = $get_selection(p);                                                      // 2
    ~ int[]{} ol = flip_coin($outline(sel, $get_side_mask()), $single_outline(sel, 3));     // 3

    for (~ int[] coord in ol)
        sel.add(coord);                                                                     // 4
    
    $set_selection(p, ol);                                                                  // 5
}
```
What this script does
1. Sets the system outline side mask to be 2 pixels in every cardinal and diagonal direction
2. Retrieves the selection in the active project as a series of pixels
3. Makes a 50/50 decision with the native function `flip_coin(T a, T b -> T)` to either outline the selection with the previously set system outline side mask, or to set the outline to a single outline (cardinal directions only) with a 3-pixel border
4. Adds the outline to the selection set
5. Sets the project selection to the combined selection set, which now consists of the previous selection and its outline

Learn more about extending _DeltaScript_ [here]().

### More on _DeltaScript_

* [API]()
* [Examples]()