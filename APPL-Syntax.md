# _APPL_ Syntax 

## What is _APPL_?

***APPL*** is a custom programming syntax being developed to allow users to define their robot's behavior in a language similar to ***C*** mixed with a dash of ***Python's*** syntactic sugar.    
 
- ***A***-lmost a 
- ***P***-rocedural 
- ***P***-rogramming 
- ***L***-anguage 

> [!Note]
> This page is a work in progress

## ANTLR Parsing Rules
```
// APPL-Parser v0.2
main : ( statement )* EOF ;

statement : assign SC
	| fun_def
	| conditional
	| expr SC
	| BREAK SC
	| return SC
	;

assign : ID EQL expr ;

fun_def : DEF ID LPAREN ( param_list )? RPAREN cblk ;

param_list : ID ( COMMA ID )* ;

conditional : if_else_stmt
	| while_loop
	| for_loop
	| for_ea_loop
	;
	
if_else_stmt : IF LPAREN expr RPAREN cblk ( ELSE else_blk )? ;

else_blk : if_else_stmt
	| cblk
	;

while_loop : WHILE LPAREN expr RPAREN cblk ;

for_loop : FOR LPAREN assign SC expr SC iteratn RPAREN cblk ;

iteratn : ID ( INCR | DECR )
    | <assoc=right> ( INCR | DECR ) ID
    | <assoc=right> ID POW_AUGOP expr
    | ID augop expr
    ;

for_ea_loop : FOR EACH ID IN ID cblk ;

cblk : LCRLYB ( statement )* RCRLYB ;

return : RETURN expr ;

expr : fun_call
	| expr INCR
	| expr DECR
	| <assoc=right> ( LGCL_NOT | NOT ) expr
	| <assoc=right> INCR expr
	| <assoc=right> DECR expr
	| <assoc=right> expr POW expr
	| expr MUL expr
	| expr DIV expr
	| expr INT_DIV expr
	| expr MOD expr
	| expr ADD expr
	| expr SUB expr
	| expr LT expr
	| expr LTE expr
	| expr GT expr
	| expr GTE expr
	| expr EQUAL expr
	| expr NOT_EQUAL expr
	| expr ( OR | LGCL_OR ) expr
	| expr ( AND | LGCL_AND ) expr
	| assign_expr
	| <assoc=right> expr POW_AUGOP expr
	| expr augop expr
	| LPAREN expr RPAREN
	| number
	| bool
	| ID
	;
	
assign_expr : LPAREN line_assign RPAREN ;

line_assign : assign ( COMMA assign )* SC ;

augop	: MUL_AUGOP
	| INTDIV_AUGOP
	| DIV_AUGOP
	| INCR_AUGOP
	| DECR_AUGOP 
	;
	
fun_call : ID LPAREN ( arg_list )? RPAREN ;

arg_list : expr ( COMMA expr )* ;

number : pos_num | neg_num ;

pos_num : INT
	| INT DOT INT
	; 

neg_num : SUB pos_num ;

bool : TRUE | FALSE ;
	
```

## ANTLR Lexing Rules
```
// APPL-Lexer v0.2

// KEYWORDS
TRUE : 'true' ;
FALSE : 'false' ;
AND : 'and' ;
OR : 'or' ;
NOT : 'not' ;
RETURN : 'return' ;
IF : 'if' ;
ELSE : 'else' ;
SWITCH : 'switch' ;
CASE : 'case' ;
DFLT : 'default' ;
DEF : 'def' ;
CONT : 'continue' ;
BREAK : 'break' ;
FOR : 'for' ;
EACH : 'each' ;
IN : 'in' ;
WHILE : 'while' ;
TRY : 'try' ;
CATCH : 'catch' ;
PRINT : 'print' ;


// AUGASSIGN OPS
POW_AUGOP : '**=' ;
MUL_AUGOP : '*=' ;
INTDIV_AUGOP : '//=' ;
DIV_AUGOP : '/=' ;
INCR_AUGOP : '+=' ;
DECR_AUGOP : '-=' ;


//        ITER OPS
INCR : '++' ;
DECR : '--' ;


//      SPECL SYMBOLS
COMMA : ',' ;
SC : ';' ;
DOT : '.' ;
LPAREN : '(' ;
RPAREN : ')' ;
LCRLYB : '{' ;
RCRLYB : '}' ;
LBRCKT : '[' ;
RBRCKT : ']' ;


// ARITH OPS
POW : '**' ;
MUL : '*' ;
INT_DIV : '//' ;
DIV : '/' ;
MOD : '%' ;
ADD : '+' ;
SUB : '-' ;


// COMPARE/RELATION OPS
EQUAL : '==' ;
NOT_EQUAL : '!=' ;
LGCL_NOT : '!' ;
LTE : '<=' ;
LT : '<' ;
GTE : '>=' ;
GT : '>' ;
EQL : '=' ;


// LOGIC OPS
LGCL_OR : '||' ;
LGCL_AND : '&&' ;

INT : [0-9]+ ;
ID : [a-zA-Z_][a-zA-Z_0-9]* ;
WS : [ \t\n\r\f]+ -> skip ;

```
 