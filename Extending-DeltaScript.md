<!-- TODO: update -->
**Note: This page is outdated. Please ignore its contents until this note has been removed. Thank you.**

_DeltaScript_ was designed to be easily extensible in three ways: 1) **adding additional base types**, 2) **defining additional native void functions** and 3) **defining additional native functions that return values**.

## Extension parser rules
The [_DeltaScript_ syntax grammar](https://github.com/jbunke/delta-time/wiki/DeltaScript-%E2%80%93-Syntax-grammar) makes provisions for extensions in the rules for `type`, `stat` (statement) and `expr` (expression). These correspond to the three extension cases highlighted above.

### 1. Extension types

These are the type production rules from the syntax grammar:

```antlr
type
: 'bool'                                    // boolean type
| 'int'                                     // int type
| 'float'                                   // float type
| 'char'                                    // character type
| 'string'                                  // string type
| 'image'                                   // image type
| 'color'                                   // color type
| type '[]'                                 // array type
| type '<>'                                 // list type
| type '{}'                                 // set type
| '{' key=type ':' val=type '}'             // map type
| '(' (type (',' type)*)? '->' ret=type ')' // function type
| ident                                     // EXTENSION TYPE
;

// included for context:
ident: IDENTIFIER;
IDENTIFIER: LEADING TRAILING*;
LEADING: '_' | 'A'..'Z' | 'a'..'z';
TRAILING: LEADING | '0'..'9';
```

A simple `ident` that was not any of the core base types (`bool`, `color`, etc.) will be treated by the parser as an extension type if it occurs in a place in the code where the parser expects there to be a type, such as in a declaration.

### 2. Extension native function call statements

These are the abridged statement production rules from the syntax grammar:

```antlr
stat
: loop_stat                                                                         // loop statement
| if_stat                                                                           // if statement
| var_def ';'                                                                       // variable definition statement
| assignment ';'                                                                    // assignment statement
| return_stat                                                                       // return statement
| col=expr '.add(' elem=expr (',' index=expr)? ');'                                 // add to collection
// ... skipped for the sake of brevity
| canvas=expr '.fill(' col=expr ',' x=expr ',' y=expr ',' w=expr ',' h=expr ');'    // fill rectangle
| path args ';'                                                                     // EXTENSION FUNCTION CALL STATEMENT
;

// included for context:
path: '$' IDENTIFIER ('.' IDENTIFIER)*;
args: '(' (expr (',' expr)*)? ')';
```

The key rule here is `path args ';'`. Any statement of this form will be treated by the parser as an extension function call statement.

Examples:
* `$my_extension_func(1.0, "test");` - Here, `path` is `$my_extension_func` and `args` is `(1.0, "test")`.
* `$try.this();` - Here, `path` is `$try.this` and `args` is `()`.

### 3. Extension native function call expressions

These are the abridged expression production rules from the syntax grammar:

```antlr
expr
: '(' expr ')'                                                         // nested expression
// SCOPED NATIVE FUNCTION EXPRESSIONS
| col=expr '.has(' elem=expr ')'                                        // collection has element expression
// ... skipped
| string=expr '.sub(' beg=expr ',' end=expr ')'                        // substring expression
// GLOBAL NATIVE FUNCTION EXPRESSIONS
| 'abs(' expr ')'                                                      // returns the absolute value
// ... skipped
| 'rgba(' r=expr ',' g=expr ',' b=expr ',' a=expr ')'                  // RGBA color expression
// FUNCTION POINTER CALL EXPRESSION
| func=expr '.call' args                                               // function pointer call
// OPERATIONS
| op=('-' | '!' | '#|') expr                                           // unary operation
| '(' type ')' expr                                                    // cast expression
| a=expr op=('+' | '-') b=expr                                         // additive operation
// ... skipped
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
| '::' ident                                                           // function reference
| path args                                                            // EXTENSION FUNCTION CALL EXPRESSION
| assignable                                                           // assignable expression
| literal                                                              // literal expression
;
```

Any statement of the form `path args` will be treated by the parser as an extension function call expression. This rule is identical to the extension statement rule with the exception of the inclusion of a trailing semicolon for statements.

## Extension checklist

In order to extend _DeltaScript_, you must...
* Extend [`ScriptVisitor`](https://github.com/jbunke/delta-time/blob/master/script/src/com/jordanbunke/delta_time/scripting/util/ScriptVisitor.java)
  * Override `visitExtensionType()` if you are implementing extension types
  * Override `visitExtFuncCallExpression()` if you are implementing extension native function call expressions
  * Override `visitExtFuncCallStatement()` if you are implementing extension native function call statements
* define corresponding [`ASTNode`](https://github.com/jbunke/delta-time/blob/master/script/src/com/jordanbunke/delta_time/scripting/ast/nodes/ASTNode.java) subclasses for extensions
  * define new subclasses of [`TypeNode`](https://github.com/jbunke/delta-time/blob/master/script/src/com/jordanbunke/delta_time/scripting/ast/nodes/types/TypeNode.java) for any extension types
  * define new subclasses of [`ExpressionNode`](https://github.com/jbunke/delta-time/blob/master/script/src/com/jordanbunke/delta_time/scripting/ast/nodes/expression/ExpressionNode.java) for any extension native function call expressions
  * define new subclasses of [`StatementNode`](https://github.com/jbunke/delta-time/blob/master/script/src/com/jordanbunke/delta_time/scripting/ast/nodes/statement/StatementNode.java) for any extension native function call statements

If you are defining new types, you must...
* add the Java classes that correspond to the extension types to the accepted base types via [`TypeCompatibility.addBaseType(Class)`](https://github.com/jbunke/delta-time/blob/master/script/src/com/jordanbunke/delta_time/scripting/util/TypeCompatibility.java) ONCE during execution before any scripts are run

## Example: _Stipple Effect_
[_Stipple Effect_](https://github.com/jbunke/stipple-effect) is a pixel art editor built on top of Delta Time. It uses [its own extension dialect](https://github.com/jbunke/stipple-effect/wiki/Scripting-API) of _DeltaScript_ as its scripting language. The dialect extends the base language by adding the `project` and `layer` types, as well as by adding numerous native function bindings such as `$get_projects() -> project[]` or `$set_frame_content(layer l, int frame_index, image content);`.

### Implementation overview

The following classes from the Stipple Effect codebase are fundamental to the language extension and illustrate best practices:

* [`SEScriptVisitor`](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/SEScriptVisitor.java) - maps the extension parser rules to valid nodes in the [syntax tree](https://en.wikipedia.org/wiki/Abstract_syntax_tree)
* [`SENodeDelegator`](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/util/SENodeDelegator.java) - disambiguates the correct type node, expression node, or statement node to send the arguments to based on the function name and number of arguments
* [`SEExtStatementNode`](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/ext_ast_nodes/statement/SEExtStatementNode.java) - abstract class that concrete extension statement nodes extend
* [`SEExtExpressionNode`](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/ext_ast_nodes/expression/SEExtExpressionNode.java) - abstract class that concrete extension expression nodes extend

And for examples of concrete extension implementations:

* Type: [`ProjectTypeNode`](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/ext_ast_nodes/type/ProjectTypeNode.java)
* Statement: [`PadNode`](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/ext_ast_nodes/statement/PadNode.java)
* Expression: [`HSVNode`](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/ext_ast_nodes/expression/HSVNode.java)

### Parser visitor showcase

This is the critical section of the parser visitor extension:

```java
public final class SEScriptVisitor extends ScriptVisitor {

    // 1) add the set of classes that correspond the the extension types "project"
    //    and "layer" to the set of base types accepted by DeltaScript

    static {
        final Set<Class<?>> extensionTypeObjects =
                Set.of(SEContext.class, LayerRep.class);

        extensionTypeObjects.forEach(TypeCompatibility::addBaseType);
    }

    // 2) override the visit functions for the extension rules that resulted in
    //    IllegalLanguageFeatureNode instantiations in the parent class

    @Override
    public SEExtTypeNode visitExtensionType(
            final ScriptParser.ExtensionTypeContext ctx
    ) {
        return SENodeDelegator.delegateType(
                TextPosition.fromToken(ctx.start), ctx.ident().getText());
    }

    @Override
    public SEExtExpressionNode visitExtFuncCallExpression(
            final ScriptParser.ExtFuncCallExpressionContext ctx
    ) {
        return SENodeDelegator.delegateExpression(
                TextPosition.fromToken(ctx.start),
                ctx.PATH().getText().substring(1),
                ctx.args().expr().stream()
                        .map(e -> (ExpressionNode) visit(e))
                        .toArray(ExpressionNode[]::new));
    }

    @Override
    public SEExtStatementNode visitExtFuncCallStatement(
            final ScriptParser.ExtFuncCallStatementContext ctx
    ) {
        return SENodeDelegator.delegateStatement(
                TextPosition.fromToken(ctx.start),
                ctx.PATH().getText().substring(1),
                ctx.args().expr().stream()
                        .map(e -> (ExpressionNode) visit(e))
                        .toArray(ExpressionNode[]::new));
    }
}
```