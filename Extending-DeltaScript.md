_DeltaScript_ was designed to be easily extensible in three ways: 1) **adding additional base types**, 2) **defining additional native void functions** and 3) **defining additional native functions that return values**.

## Extension parser rules
Here

## Example: _Stipple Effect_
[_Stipple Effect_]() is a pixel art editor built on top of Delta Time. It uses [its own extension dialect]() of _DeltaScript_ as its scripting language. The dialect extends the base language by adding the `project` and `layer` types, as well as by adding numerous native function bindings such as `$get_projects() -> project[]` or `$set_frame_content(layer l, int frame_index, image content);`.

The following classes from the Stipple Effect codebase are fundamental to the language extension and illustrate best practices:
* [SEScriptVisitor](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/SEScriptVisitor.java) - maps the extension parser rules to valid nodes in the [syntax tree](https://en.wikipedia.org/wiki/Abstract_syntax_tree)
* [SENodeDelegator](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/util/SENodeDelegator.java)
* [SEExtStatementNode](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/ext_ast_nodes/statement/SEExtStatementNode.java)
* [SEExtExpressionNode](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/ext_ast_nodes/expression/SEExtExpressionNode.java)
And for examples of concrete extension implementations:
* Type: [ProjectTypeNode](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/ext_ast_nodes/type/ProjectTypeNode.java)
* Statement: [PadNode](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/ext_ast_nodes/statement/PadNode.java)
* Expression: [HSVNode](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/ext_ast_nodes/expression/HSVNode.java)