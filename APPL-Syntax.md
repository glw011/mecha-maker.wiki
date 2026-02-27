> [!Note]
> This page is a work in progress

### FAQs
---

#### **Q:** What is _APPL_?

***APPL*** is a custom programming syntax being developed to allow users to define their robot's behavior using a simplified coding language with a syntactic structure based on the ***C*** family of languages. ***APPL*** simplifies this structure by removing type definitions and mixing in a dash of ***Python's*** syntactic sugar.

#### **Q:** Why call it '_APPL_'?

***APPL*** is actually an accidentally discovered acronym for...    
 
- ***A***-lmost 
- ***P***-rocedural 
- ***P***-rogramming 
- ***L***-anguage

### _ANTLR_ Grammar 
--- 
#### _APPL_ Parser - _v0.5_

```
main : ( statement )* EOF ;

statement : assign SC
	| fun_def
	| conditional
	| expr SC
	| return SC
	;

assign : ID EQL expr ;

fun_def : KW_DEF ID LPAREN ( param_list )? RPAREN cblk ;

param_list : ID ( COMMA ID )* ;

conditional : if_else_stmt
	| while_loop
	| for_loop
	| for_ea_loop
	;
	
if_else_stmt : KW_IF LPAREN expr RPAREN cblk ( else_blk )? ;

else_blk : KW_ELSE ( if_else_stmt | cblk ) ;

while_loop : KW_WHILE LPAREN expr RPAREN cblk ;

for_loop : KW_FOR LPAREN assign SC expr SC iteratn RPAREN cblk ;

// needs arrays then change 2nd 'ID' match with array rule having '| ID'
for_ea_loop : KW_FOR KW_EACH ID KW_IN ID cblk ;

cblk : LCRLYB ( statement )* RCRLYB ;

return : KW_RETURN expr 
    | KW_RETURN
    ;
	
expr : fun_call
    | operatn
    | factor
    ;
	
operatn : unary_oprtn
    | binary_oprtn
    ;
    
unary_oprtn : iteratn
    | <assoc=right> prefx_unary_oprtn
    ;
    
iteratn : factor ( INCR | DECR ) ;
	
prefx_unary_oprtn : negatn
    | ( INCR | DECR ) factor ;
    
negatn : ( LGCL_NOT | KW_NOT ) factor ;

binary_oprtn : arth_bin_op
    | comparison
    | factor ( KW_OR | LGCL_OR ) factor
    | factor ( KW_AND | LGCL_AND ) factor
    | aug_bin_op
    ;
    
arth_bin_op : <assoc=right> factor POW factor
    | factor MUL factor
	| factor DIV factor
	| factor INT_DIV factor
	| factor MOD factor
	| factor ADD factor
	| factor SUB factor
	;
	
comparison : factor LT factor
    | factor LTE factor
	| factor GT factor
	| factor GTE factor
	| factor EQUAL factor
	| factor NOT_EQUAL factor
	;
	
aug_bin_op : <assoc=right> factor POW_AUGOP factor
	| factor augop factor
    ;

augop : MUL_AUGOP
	| INTDIV_AUGOP
	| DIV_AUGOP
	| INCR_AUGOP
	| DECR_AUGOP 
	;
	
factor : LPAREN expr RPAREN
	| number
	| booln
	| ID
	;
	
fun_call : ID LPAREN ( arg_list )? RPAREN ;

arg_list : expr ( COMMA expr )* ;

number : pos_num | neg_num ;

pos_num : INT | FLT ;

neg_num : SUB pos_num ;

booln : KW_TRUE | KW_FALSE ;
	
```

#### _APPL_ Lexer Tokens - _v0.5_
---

##### _Keywords_
```
KW_TRUE : 'true' ;
KW_FALSE : 'false' ;
KW_AND : 'and' ;
KW_OR : 'or' ;
KW_NOT : 'not' ;
KW_RETURN : 'return' ;
KW_IF : 'if' ;
KW_ELSE : 'else' ;
KW_SWITCH : 'switch' ;
KW_CASE : 'case' ;
KW_DFLT : 'default' ;
KW_DEF : 'def' ;
KW_CONT : 'continue' ;
KW_BREAK : 'break' ;
KW_FOR : 'for' ;
KW_EACH : 'each' ;
KW_IN : 'in' ;
KW_WHILE : 'while' ;
KW_TRY : 'try' ;
KW_CATCH : 'catch' ;
KW_PRINT : 'print' ;
```

##### _Aug-Assign_
```
POW_AUGOP : '**=' ;
MUL_AUGOP : '*=' ;
INTDIV_AUGOP : '//=' ;
DIV_AUGOP : '/=' ;
INCR_AUGOP : '+=' ;
DECR_AUGOP : '-=' ;
```

##### _Iter Operators_
```
INCR : '++' ;
DECR : '--' ;
```

##### _Reserved Symbols_
```
COMMA : ',' ;
SC : ';' ;
DOT : '.' ;
LPAREN : '(' ;
RPAREN : ')' ;
LCRLYB : '{' ;
RCRLYB : '}' ;
LBRCKT : '[' ;
RBRCKT : ']' ;
```

##### _Arithmetic Operators_
```
POW : '**' ;
MUL : '*' ;
INT_DIV : '//' ;
DIV : '/' ;
MOD : '%' ;
ADD : '+' ;
SUB : '-' ;
```

##### _Relation Operators_
```
EQUAL : '==' ;
NOT_EQUAL : '!=' ;
LGCL_NOT : '!' ;
LTE : '<=' ;
LT : '<' ;
GTE : '>=' ;
GT : '>' ;
EQL : '=' ;
```

##### _Logic Operators_
```
LGCL_OR : '||' ;
LGCL_AND : '&&' ;
```

##### _Float/Integer_
```
FLT : [0-9]*'.'[0-9]+ ;
INT : [0-9]+ ;
```

##### _Identifier_
```
ID : [a-zA-Z_][a-zA-Z_0-9]* ;
```

##### _Whitespace_
```
WS : [ \t\n\r\f]+ -> skip ;
```
 