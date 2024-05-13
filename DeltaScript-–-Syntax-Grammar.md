The following is a [grammar](https://en.wikipedia.org/wiki/Formal_grammar) that defines a syntactically correct _DeltaScript_ file.

There are three production rule component suffixes to be aware of:
* `a?` - signifies an optional rule component (`a` can occur 0 or 1 times)
* `a+` - signifies a repeatable rule component (`a` can occur x times where x > 0)
* `a*` - signifies an optional, repeatable rule component (`a` can occur x times where x >= 0)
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
| map=expr '.define(' key=expr ',' val=expr ');'                                                      // define map entry = Map.put() in Java
| canvas=expr '.draw(' img=expr ',' x=expr ',' y=expr ');'                                            // draw image onto canvas
| canvas=expr '.dot(' col=expr ',' x=expr ',' y=expr ');'                                             // set single pixel color
| canvas=expr '.line(' col=expr ',' breadth=expr ',' x1=expr ',' y1=expr ',' x2=expr ',' y2=expr ');' // draw line
| canvas=expr '.fill(' col=expr ',' x=expr ',' y=expr ',' w=expr ',' h=expr ');'                      // fill rectangle
// EXTENSION FUNCTION STATEMENTS
| path args ';'
;

return_stat: RETURN expr? SEMICOLON;

loop_stat
: while_def body                            #WhileLoop
| iteration_def body                        #IteratorLoop
| for_def body                              #ForLoop
| DO body while_def SEMICOLON               #DoWhileLoop
;

iteration_def: FOR LPAREN
declaration IN expr RPAREN;

while_def: WHILE LPAREN expr RPAREN;

for_def: FOR LPAREN var_init SEMICOLON
expr SEMICOLON assignment RPAREN;

if_stat: if_def (ELSE if_def)*
(ELSE elseBody=body)?;

if_def: IF LPAREN cond=expr RPAREN body;

expr
: LPAREN expr RPAREN                        #NestedExpression
| col=expr HAS LPAREN elem=expr RPAREN      #ContainsExpression
| map=expr LOOKUP LPAREN elem=expr RPAREN   #MapLookupExpression
| map=expr KEYS LPAREN RPAREN               #MapKeysetExpression
| c=expr op=(RED | GREEN | BLUE | ALPHA)    #ColorChannelExpression
| ABS LPAREN expr RPAREN                    #AbsoluteExpression
| MIN LPAREN expr RPAREN                    #MinCollectionExpression
| MIN LPAREN a=expr COMMA b=expr RPAREN     #MinTwoArgExpression
| MAX LPAREN expr RPAREN                    #MaxCollectionExpression
| MAX LPAREN a=expr COMMA b=expr RPAREN     #MaxTwoArgExpression
| CLAMP LPAREN min=expr COMMA val=expr
  COMMA max=expr RPAREN                     #ClampExpression
| RAND LPAREN RPAREN                        #RandomExpression
| RAND LPAREN min=expr COMMA
  max=expr RPAREN                           #RandomTwoArgExpression
| PROB LPAREN expr RPAREN                   #ProbabilityExpression
| FLIP_COIN LPAREN RPAREN                   #FlipCoinBoolExpression
| FLIP_COIN LPAREN t=expr COMMA
  f=expr RPAREN                             #FlipCoinArgExpression
| FROM LPAREN expr RPAREN                   #ImageFromPathExpression
| BLANK LPAREN width=expr
  COMMA height=expr RPAREN                  #ImageOfBoundsExpression
| TEX_COL_REPL LPAREN texture=expr COMMA
  lookup=expr COMMA replace=expr RPAREN     #TextureColorReplaceExpression
| GEN_LOOKUP LPAREN source=expr COMMA
  vert=expr RPAREN                          #GenLookupExpression
| img=expr SECTION LPAREN x=expr COMMA
  y=expr COMMA w=expr COMMA h=expr RPAREN   #ImageSectionExpression
| img=expr PIXEL LPAREN x=expr
  COMMA y=expr RPAREN                       #ColorAtPixelExpression
| expr op=(WIDTH | HEIGHT)                  #ImageBoundExpression
| RGB LPAREN r=expr COMMA g=expr
  COMMA b=expr RPAREN                       #RGBColorExpression
| RGBA LPAREN r=expr COMMA g=expr
  COMMA b=expr COMMA a=expr RPAREN          #RGBAColorExpression
| string=expr AT LPAREN index=expr RPAREN   #CharAtExpression
| string=expr SUB LPAREN beg=expr
  COMMA end=expr RPAREN                     #SubstringExpression
// Higher-order function call comes after natives with owners
| func=expr CALL args                       #HOFuncCallExpression
| op=(MINUS | NOT | SIZE) expr              #UnaryExpression
| LPAREN type RPAREN expr                   #CastExpression
| a=expr op=(PLUS | MINUS) b=expr           #ArithmeticBinExpression
| a=expr op=(TIMES | DIVIDE | MOD) b=expr   #MultBinExpression
| a=expr RAISE b=expr                       #PowerBinExpression
| a=expr op=(EQUAL | NOT_EQUAL |
  GT | LT | GEQ | LEQ) b=expr               #ComparisonBinExpression
| a=expr op=(OR | AND) b=expr               #LogicBinExpression
| cond=expr QUESTION if=expr
  COLON else=expr                           #TernaryExpression
| LCURLY k_v_pairs RCURLY                   #ExplicitMapExpression
| LBRACKET expr (COMMA expr)* RBRACKET      #ExplicitArrayExpression
| LT expr (COMMA expr)* GT                  #ExplicitListExpression
| LCURLY expr (COMMA expr)* RCURLY          #ExplicitSetExpression
| NEW type LBRACKET expr RBRACKET           #NewArrayExpression
| NEW type LT GT                            #NewListExpression
| NEW type LCURLY RCURLY                    #NewSetExpression
| NEW LCURLY kt=type COLON vt=type RCURLY   #NewMapExpression
| ident args                                #FunctionCallExpression
| DEF ident                                 #HOFuncExpression
| PATH args                                 #ExtFuncCallExpression
| assignable                                #AssignableExpression
| literal                                   #LiteralExpression
;

k_v_pairs: k_v_pair (COMMA k_v_pair)*;

k_v_pair: key=expr COLON val=expr;

args: LPAREN (expr (COMMA expr)*)? RPAREN;

assignment
: assignable ASSIGN expr                    #StandardAssignment
| assignable INCREMENT                      #IncrementAssignment
| assignable DECREMENT                      #DecrementAssignment
| assignable ADD_ASSIGN expr                #AddAssignment
| assignable SUB_ASSIGN expr                #SubAssignment
| assignable MUL_ASSIGN expr                #MultAssignment
| assignable DIV_ASSIGN expr                #DivAssignmnet
| assignable MOD_ASSIGN expr                #ModAssignment
| assignable AND_ASSIGN expr                #AndAssignment
| assignable OR_ASSIGN expr                 #OrAssignment
;

var_init: declaration ASSIGN expr;

var_def
: declaration                               #ImplicitVarDef
| var_init                                  #ExplicitVarDef
;

assignable
: ident                                     #SimpleAssignable
| ident LT expr GT                          #ListAssignable
| ident LBRACKET expr RBRACKET              #ArrayAssignable
;

ident: IDENTIFIER;

literal
: STRING_LIT                                #StringLiteral
| CHAR_LIT                                  #CharLiteral
| COL_LIT                                   #ColorLiteral
| int_lit                                   #IntLiteral
| FLOAT_LIT                                 #FloatLiteral
| bool_lit                                  #BoolLiteral
;

int_lit: HEX_LIT                            #Hexadecimal
| DEC_LIT                                   #Decimal
;

bool_lit: TRUE                              #True
| FALSE                                     #False
;

```