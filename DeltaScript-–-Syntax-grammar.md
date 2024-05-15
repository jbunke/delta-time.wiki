The following is a [grammar](https://en.wikipedia.org/wiki/Formal_grammar) that defines a script that is syntactically correct. _DeltaScript_ uses [ANTLR v4](https://github.com/antlr/antlr4) to compile its grammar. This is a slightly modified version of the grammar designed to be more readable. The original lexer and parser grammars in the codebase that are compiled to produce the generated Java lexer, parser and visitor interface that actually power the native implementation of the language can be found [here](https://github.com/jbunke/delta-time/tree/master/script/antlr).

There are three production rule component suffixes to be aware of:
* `a?` - signifies an optional rule component (`a` can occur 0 or 1 times)
* `a+` - signifies a repeatable rule component (`a` can occur x times, where x > 0)
* `a*` - signifies an optional, repeatable rule component (`a` can occur x times, where x >= 0)

Let us use `head_rule` as an example. `head_rule` is the rule with the largest scope that the entire script file must comply with. A valid script consists of a nameless head function and an optional number of helper functions. This is represented in the rule as `signature func_body helper*`, where `signature` is the type signature of the head function, `func_body` is the function body of the head function, and `helper*` are any potential helper functions in the script.

```antlr
head_rule: signature func_body helper*;

helper: ident signature func_body;

func_body
: body                                      // standard function body
| '->' expr                                 // single expression shorthand
;

signature
: '(' param_list? ')'                       // returns nothing
| '(' param_list? '->' type ')'             // type return signature
;

param_list: declaration (',' declaration)*;

declaration: ('final' | '~')? type ident;

type
: 'bool'                                    // boolean type
| 'int'                                     // signed 32-bit int type
| 'float'                                   // float type - actually represented as a double-precision float internally
| 'char'                                    // character type
| 'string'                                  // string type
| 'image'                                   // image type
| 'color'                                   // color type
| type '[]'                                 // array type
| type '<>'                                 // list type
| type '{}'                                 // set type
| '{' key=type ':' val=type '}'             // map type
| '(' (type (',' type)*)? '->' ret=type ')' // function type
| ident                                     // extension type
;

body
: stat                                      // single statement body
| '{' stat* '}'                             // complex body
;

stat
: loop_stat                                 // loop statement
| if_stat                                   // if statement
| var_def ';'                               // variable definition statement
| assignment ';'                            // assignment statement
| return_stat                               // return statement
// SCOPED NATIVE FUNCTION STATEMENTS
| col=expr '.add(' elem=expr (',' index=expr)? ');'                                                   // add to collection
| col=expr '.remove(' arg=expr ');'                                                                   // remove from collection
| map=expr '.define(' key=expr ',' val=expr ');'                                                      // define map entry = Map::put in Java
| canvas=expr '.draw(' img=expr ',' x=expr ',' y=expr ');'                                            // draw image onto canvas
| canvas=expr '.dot(' col=expr ',' x=expr ',' y=expr ');'                                             // set single pixel color
| canvas=expr '.line(' col=expr ',' breadth=expr ',' x1=expr ',' y1=expr ',' x2=expr ',' y2=expr ');' // draw line
| canvas=expr '.fill(' col=expr ',' x=expr ',' y=expr ',' w=expr ',' h=expr ');'                      // fill rectangle
// EXTENSION FUNCTION STATEMENTS
| path args ';'
;

return_stat: 'return' expr? ';';

loop_stat
: while_def body                            // while loop
| iteration_def body                        // iterator / enhanced for loop
| for_def body                              // for loop
| 'do' body while_def ';'                   // do while loop
;

iteration_def: 'for(' declaration 'in' expr ')';

while_def: 'while(' expr ')';

for_def: 'for(' var_init ';' expr ';' assignment ')';

if_stat: if_def ('else' if_def)* ('else' elseBody=body)?;

if_def: 'if(' cond=expr ')' body;

expr
: '(' expr ')'                                                         // nested expression
// SCOPED NATIVE FUNCTION EXPRESSIONS
| col=expr '.has' elem=expr ')'                                        // collection has element expression ≅ Collection::contains in Java
| map=expr '.lookup(' elem=expr ')'                                    // map lookup expression = Map::get in Java
| map=expr '.keys()'                                                   // map key set expression
| c=expr '.' op=(RED | GREEN | BLUE | ALPHA)                           // color channel expression
| img=expr '.section(' x=expr ',' y=expr ',' w=expr ',' h=expr ')'     // image section expression
| img=expr '.pixel(' x=expr ',' y=expr ')'                             // color at pixel expression
| expr '.' op=(WIDTH | HEIGHT)                                         // image bound expression
| string=expr '.at(' index=expr ')'                                    // character at index expression
| string=expr '.sub(' beg=expr ',' end=expr ')'                        // substring expression
// GLOBAL NATIVE FUNCTION EXPRESSIONS
| 'abs(' expr ')'                                                      // returns the absolute value (magnitude) of an int or float expression
| 'min(' expr ')'                                                      // returns the minimum of a collection (array, list or set) of int or float values
| 'min(' a=expr ',' b=expr ')'                                         // returns the minimum of two int or float values
| 'max(' expr ')'                                                      // returns the maximum of a collection (array, list or set) of int or float values
| 'max(' a=expr ',' b=expr ')'                                         // returns the maximum of two int or float values
| 'clamp(' min=expr ',' val=expr ',' max=expr ')'                      // clamp(min_v, v, max_v) <=> min(max(min_v, v), max_v)
| 'rand()'                                                             // returns a random float 0.0 <= f < 1.0
| 'rand(' min=expr ',' max=expr ')'                                    // random range expression; min is inclusive, max is exclusive
| 'prob(' expr ')'                                                     // probability expression - prob(p) returns true iff a random float 0.0 <= f < 1.0 is less than p
| 'flip_coin()'                                                        // flip coin expression - flip_coin() <=> prob(0.5)
| 'flip_coin(' t=expr ',' f=expr ')'                                   // shorthand syntax - flip_coin(a, b) <=> flip_coin() ? a : b
| 'from(' expr ')'                                                     // image from file path expression
| 'blank(' width=expr ',' height=expr ')'                              // new image of bounds expression
| 'tex_col_repl(' texture=expr ',' lookup=expr ',' replace=expr ')'    // texture color replace expression
| 'gen_lookup(' source=expr ',' vert=expr ')'                          // generate lookup texture expression
| 'rgb(' r=expr ',' g=expr ',' b=expr ')'                              // RGB color expression
| 'rgba(' r=expr ',' g=expr ',' b=expr ',' a=expr ')'                  // RGBA color expression
// HIGHER-ORDER FUNCTION EXPRESSION
| func=expr '.call' args                                               // higher-order function call
// OPERATIONS
| op=('-' | '!' | '#|') expr                                           // unary operation
| '(' type ')' expr                                                    // cast expression
| a=expr op=('+' | '-') b=expr                                         // additive operation
| a=expr op=('*' | '/' | '%') b=expr                                   // multiplicative operation
| a=expr '^' b=expr                                                    // exponentiation operation
| a=expr op=('==' | '!=' | '>' | '<' | '>=' | '<=') b=expr             // comparison operation
| a=expr op=('||' | '&&') b=expr                                       // logical binary operation
| cond=expr '?' if=expr ':' else=expr                                  // ternary expression
// EXPLICIT DATA STRUCTURE DEFINITIONS
| '{' k_v_pairs '}'                                                    // explicit map expression
| '[' expr (',' expr)* ']'                                             // explicit array expression
| '<' expr (',' expr)* '>'                                             // explicit list expression
| '{' expr (',' expr)* '}'                                             // explicit set expression
// NEW/EMPTY DATA STRUCTURE DEFINITIONS
| 'new' type '[' expr ']'                                              // new array expression
| 'new' type '<>'                                                      // new list expression
| 'new' type '{}'                                                      // new set expression
| 'new{' kt=type ':' vt=type '}'                                       // new map expression
// MISCELLANEOUS
| ident args                                                           // function call expression
| '::' ident                                                           // higher-order function reference
| path args                                                            // extension function call expression
| assignable                                                           // assignable expression
| literal                                                              // literal expression
;

RED: 'red' | 'r';
GREEN: 'green' | 'g';
BLUE: 'blue' | 'b';
ALPHA: 'alpha' | 'a';
WIDTH: 'width' | 'w';
HEIGHT: 'height' | 'h';

k_v_pairs: k_v_pair (',' k_v_pair)*;

k_v_pair: key=expr ':' val=expr;

args: '(' (expr (',' expr)*)? ')';

assignment
: assignable '=' expr                       // standard assignment
| assignable '++'                           // increment assignment (cannot be treated as expression)
| assignable '--'                           // decrement assignment (cannot be treated as expression)
| assignable '+=' expr                      // addition assignment
| assignable '-=' expr                      // subtraction assignment
| assignable '*=' expr                      // multiplication assignment
| assignable '/=' expr                      // division assignment
| assignable '%=' expr                      // modulo assignment
| assignable '&=' expr                      // and assignment
| assignable '|=' expr                      // or assignment
;

var_init: declaration '=' expr;

var_def
: declaration                               // variable declaration
| var_init                                  // variable initialization
;

assignable
: ident                                     // simple assignable
| ident '<' expr '>'                        // list assignable
| ident '[' expr ']'                        // array assignable
;

ident: IDENTIFIER;

IDENTIFIER: LEADING TRAILING*;
LEADING: '_' | 'A'..'Z' | 'a'..'z';
TRAILING: LEADING | '0'..'9';

path: '$' IDENTIFIER ('.' IDENTIFIER)*;

literal
: '"' ... '"'                               // conventional string literal with support for escape chars '\n' - new line, '\\' - backslash, '\t' - tab, '\"' - double quotes and '\'' - single quotes
| '\'' ... '\''                             // char literal in ASCII range
| '#' CHANNEL CHANNEL CHANNEL CHANNEL?      // 6- or 8-digit hexadecimal color literal
| DEC_LIT | HEX_LIT                         // integer literal
| FLOAT_LIT                                 // float literal
| 'true' | 'false'                          // boolean literal
;

CHANNEL: HEX_DIGIT HEX_DIGIT;
HEX_LIT: '0x' HEX_DIGIT+;
DEC_LIT: DIGIT+;
FLOAT_LIT: (DIGIT+ '.' DIGIT+) | (DIGIT+ 'f');

DIGIT: '0'..'9';
HEX_DIGIT: DIGIT | 'a'..'f';

```