_DeltaScript_ was designed to be easily extensible in three ways: 1) **adding additional base types**, 2) **defining additional native void functions** and 3) **defining additional native functions that return values**.

## Extension parser rules
Here

## Example: _Stipple Effect_
[_Stipple Effect_]() is a pixel art editor built on top of Delta Time. It uses [its own extension dialect]() of _DeltaScript_ as its scripting language. The dialect extends the base language by adding the `project` and `layer` types, as well as by adding numerous native function bindings such as `$get_projects() -> project[]` or `$set_frame_content(layer l, int frame_index, image content);`.

### Implementation overview

The following classes from the Stipple Effect codebase are fundamental to the language extension and illustrate best practices:

* [SEScriptVisitor](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/SEScriptVisitor.java) - maps the extension parser rules to valid nodes in the [syntax tree](https://en.wikipedia.org/wiki/Abstract_syntax_tree)
* [SENodeDelegator](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/util/SENodeDelegator.java) - disambiguates the correct type node, expression node, or statement node to send the arguments to based on the function name and number of arguments
* [SEExtStatementNode](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/ext_ast_nodes/statement/SEExtStatementNode.java) - abstract class that concrete extension statement nodes extend
* [SEExtExpressionNode](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/ext_ast_nodes/expression/SEExtExpressionNode.java) - abstract class that concrete extension expression nodes extend

And for examples of concrete extension implementations:

* Type: [ProjectTypeNode](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/ext_ast_nodes/type/ProjectTypeNode.java)
* Statement: [PadNode](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/ext_ast_nodes/statement/PadNode.java)
* Expression: [HSVNode](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/ext_ast_nodes/expression/HSVNode.java)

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