
> [!WARNING]
> **Grammar Version _OUTDATED_!**
> \- _This page defines `v0.1` of the **_APPL_ Grammar** in EBNF and needs to be updated..._
> - Please refer to the [_APPL Syntax_](https://github.com/glw011/mecha-maker/wiki/APPL-Syntax) page for current version


### _Root_
```
<program> ::= <instructions> END

<instructions> ::= <instructions> <statement> | <statement>
		 
<statement> ::= <simple_stmt> | <compound_stmt>

<simple_stmt> ::= <assign_stmt> SC
		| <ret_stmt> SC
		| <break_stmt> SC 
		| <iter_stmt> SC

<compound_stmt> ::= <block> 
		  | <fdef_stmt> 
		  | <condtnl_stmt>
```
### _Simple Statements_
``` 
<assign_stmt> ::= <id> EQL <exp>

<ret_stmt> ::= RETURN <exp>

<break_stmt> ::= BREAK

<iter_stmt> ::= <iterate> 
    	      | <augassign>

<iterate> ::= <increment> 
    	    | <decrement>
	    
<increment> ::= <id> INCR

<decrement> ::= <id> DECR

<augassign> ::= <id> <augassign_op> <exp>

<augassign_op> ::= INCR_AUGOP 
		 | DECR_AUGOP
		 | MULT_AUGOP
		 | DIVD_AUGOP
		 | EXPN_AUGOP
		 | INTDIVD_AUGOP
```


### _Compound Statements_
```
<block> ::= LCRLYB <inner_block> RCRLYB

<inner_block> ::= ( <statement> )*

<fdef_stmt> ::= DEF <id> <fdef_params> <block>

<fdef_params> ::= LPAREN <fun_params> RPAREN

<fun_params> ::= ( <id> ( COMMA <id> )* )?

<condtnl_stmt> ::=  <if_stmt> 
		  | <while_stmt> 
		  | <for_stmt>

<if_stmt> ::= IF <cond_list> <block> | IF <condition> <block> <else_block>

<else_block> ::= ELSE <block>

<condition> ::= LPAREN <exp> RPAREN

<while_stmt> ::= WHILE <cond_list> <block>

<for_stmt> ::= FOR <for_params> <block> | <for_ea_stmt>
	     
<for_ea_stmt> ::= FOR EACH <id> IN <list> DO <block>

<for_params> ::= LPAREN <fcntr> SC <fcond> SC <fstep> RPAREN

<fcntr> ::= ( <assign_stmt> )?

<fcond> ::= ( <exp> )?

<fstep> ::= ( <iter_stmt> )?
```


### _Expressions_
```
<exp> ::= <disjunct> IF <disjunct> ELSE <exp> | <disjunct> 

<assign_exp> ::= LPAREN <assignments> RPAREN

<assignments> ::= <assign_stmt> ( COMMA <assign_stmt> )* SC

<disjunct> ::= <conjunct> ( LGCL_OR <conjunct> )+ | <conjunct>

<conjunct> ::= <negate> ( LGCL_AND <negate> )+ | <negate>

<negate> ::= NOT <negate> | <comparison>

<comparison> ::= <arith_exp> <compare> | <arith_exp>

<compare> ::= <eql_comp> 
	    | <neql_comp> 
            | <lte_comp> 
            | <lt_comp> 
            | <gte_comp> 
            | <gt_comp>
	 
<eql_comp> ::= EQUAL <num_val>
<neql_comp> ::= NOT_EQUAL <num_val>
<lte_comp> ::= LTE <num_val>
<lt_comp> ::= LT <num_val>
<gte_comp> ::= GTE <num_val>
<gt_comp> ::= GT <num_val>

<num_val> ::= ( LPAREN )? <arith_exp> ( RPAREN )? 

<arith_exp> ::= <arith_exp> ADD <operand> 
	      | <arith_exp> SUB <operand> 
              | <operand>

<operand> ::= <operand> MULT <factor> 
 	    | <operand> DIV <factor> 
 	    | <operand> INT_DIV <factor> 
	    | <operand> MOD <factor> 
	    | <factor> 

<factor> ::= LPAREN <arith_exp> RPAREN | <expontl>
       
<expontl> ::= <term> EXPNTL <factor> 
	    | <term>

<term> ::= <id> | <literal>

<literal> ::= <bool> 
    	    | <string> 
    	    | <number> 
    	    | <list> 
	
<list> ::= LBRCKT <term_list> RBRCKT

<term_list> ::= <term> ( COMMA <term> )* | E
              
<string> ::= QUOTE <string_char> QUOTE

<string_char> ::= ( LCHAR )* <string_char> 
   		| ( UCHAR )* <string_char> 
   		| ( <digit> )* <string_char> 
   		| ( <wht_spc> )* <string_char> 
   		| ( <symbl> )* <string_char> 
   		| E

<number> ::= <pos_num> | <neg_num>

<pos_num> ::= ( ZERO |  NZDIG ( <digit> )* ) ( DOT ( <digit> )+ )?

<neg_num> ::= SUB <pos_num>
	   
<id> ::= ( LCHAR | UCHAR ) ( <id_chars> )*
	    	
<wht_spc> ::= ( <wsc> )+
            
<idchars> ::= UCHAR | LCHAR | <digit> | UNSCR

<bool> ::= TRUE | FALSE

<digit> ::= ZERO | NZDIG

<wsc> ::= SPC | NEWL | TAB
```
  
  
## **Terminals**
---
  
### _Chars/Digits_
```
UCHAR ::= [A-Z]
LCHAR ::= [a-z]
NZDIG ::= [0-9]
ZERO ::= 0
```


### _SYMBOLS_
```
LPAREN ::= "("
RPAREN ::= ")"
LBRCKT ::= "["
RBRCKT ::= "]"
LCRLYB ::= "{"
RCRLYB ::= "}"
COLON ::= ":"
COMMA ::= ","
QUOTE ::= "\""
SPC ::= " "
NEWL ::= "\n"
TAB ::= "\t"
UNSCR ::= "_"
SYMBL ::= [!@#$?]
DOT ::= "."
```


### _Keywords_
```
TRUE ::= "true"
FALSE ::= "false"
RETURN ::= "return"
CONTINUE ::= "continue"
BREAK ::= "break"
TRY ::= "try"
CATCH ::= "catch"
IF ::= "if"
ELSE ::= "else"
FOR ::= "for"
EACH ::= "each"
IN ::= "in"
DO ::= "do"
WHILE ::= "while"
DEF ::= "def"
SWITCH ::= "switch"
CASE ::= "case"
PRINT ::= "print"
SC ::= ";"
END ::= "\nENDPROG\n"
E ::= \epsilon
```


### _Equality Operators_
```
EQUAL ::= "=="
NOT_EQUAL ::= "!="
NOT ::= "!"
```

### _Augmented Assignment Operators_
```
INCR_AUGOP ::= "+="
DECR_AUGOP ::= "-="
MULT_AUGOP ::= "*="
EXPN_AUGOP ::= "**="
DIVD_AUGOP ::= "/="
INTDIVD_AUGOP ::= "//="
```


### _Iteration Operators_
```
INCR ::= "++"
DECR ::= "--"
```


### _Arithmetic Operators_
```
EQL ::= "="
ADD ::= "+"
SUB ::= "-"
EXPNTL ::= "**"
MULT ::= "*"
INT_DIV ::= "//"
DIV ::= "/"
MOD ::= "%"
```


### _Relation Operators_
```
LTE ::= "<="
LT ::= "<"
GTE ::= ">="
GT ::= ">"
```


### _Logic Operators_
```
LGCL_OR ::= "||"
LGCL_AND ::= "&&"
```
