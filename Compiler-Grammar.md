#### GRAMMAR                        
''' Root
<program> ::= <instructions> "\nENDPROG\n"

<instructions> ::= <instructions> <statement> | <statement>
		 
<statement> ::= <simple_stmt> 
	      	  | <compound_stmt>

<simple_stmt> ::= <assign_stmt> ( <wsc> )* ";"
				| <ret_stmt> ( <wsc> )* ";"
				| <break_stmt> ( <wsc> )* ";" 
				| <iter_stmt> ( <wsc> )* ";"

<compound_stmt> ::= <block> 
				  | <fdef_stmt> 
				  | <condtnl_stmt>

'''
/*    SIMPLE STATEMENTS		*/ 

<assign_stmt> ::= <id> " = " <exp>

<ret_stmt> ::= "RETURN" ( " " )? <exp>

<break_stmt> ::= "BREAK" ( " " )?

<iter_stmt> ::= <iterate> 
	    	  | <augassign>

<iterate> ::= <increment> 
	    	| <decrement>
	    
<increment> ::= <id> "++"

<decrement> ::= <id> "--"

<augassign> ::= <id> ( " " )? <augassign_op> ( " " )? <exp>

<augassign_op> ::= "+=" 
				 | "-="
				 | "*="
				 | "/="
				 | "**="


/* 		COMPOUND STATEMENTS		*/
<block> ::= ( " " )? "{" <inner_block> ( <wsc> )? "}" ( " " )?

<inner_block> ::= ( <statement> )*

<fdef_stmt> ::= "def " <id> <fdef_params> <block>

<fdef_params> ::= "(" ( " " )? <fun_params> ( " " )? ")"

<fun_params> ::= ( <id> ( "," ( " " )? <id> )* )?

<condtnl_stmt> ::=  <if_stmt> 
	 			  | <while_stmt> 
	 			  | <for_stmt>

<if_stmt> ::= "if " <cond_list> <block> | "if " <cond_list> <block> <else_block>

<else_block> ::= "else " <block>

<cond_list> ::= "(" ( " " )? <conditions> ( " " )? ")"

<conditions> ::= <conditions> ", " <cond> | <cond>

<cond> ::= <bool> | <exp>

<while_stmt> ::= "while " <cond_list> <block>

<for_stmt> ::= "for" ( " " )? <for_params> <block> | <for_ea_stmt>
	     
<for_ea_stmt> ::= "for" ( " " )? "each " <id> " in " <list> " do " <block>

<for_params> ::= "(" <fcntr> ";" <fcond> ";" <fstep> ")"

<fcntr> ::= ( ( " " )? <assign_stmt> ( " " )? )?

<fcond> ::= ( ( " " )? <cond> ( " " )? )?

<fstep> ::= ( ( " " )? <iter_stmt> ( " " )? )?


/*		EXPRESSIONS		*/
<exp> ::= <disjunct> "if " <disjunct> "else " <exp> | <disjunct> 

<assign_exp> ::= "(" ( <wsc> )* <assignments> ( <wsc> )* ")"

<assignments> ::= <assign_stmt> ( ", " <assign_stmt> )* ( " " )? ";"

<disjunct> ::= <conjunct> ( ( " " )? "||" ( " " )? <conjunct> )+ | <conjunct>

<conjunct> ::= <negate> ( ( " " )? "&&" ( " " )? <negate> )+ | <negate>

<negate> ::= "!" ( " " )? <negate> | <comparison>

<comparison> ::= <arith_exp> <compare> | <arith_exp>

<compare> ::= <eql_comp> 
		    | <neql_comp> 
            | <lte_comp> 
            | <lt_comp> 
            | <gte_comp> 
            | <gt_comp>
	 
<eql_comp> ::= "==" ( " " )? <num_val>
<neql_comp> ::= "!=" ( " " )? <num_val>
<lte_comp> ::= "<=" ( " " )? <num_val>
<lt_comp> ::= "<" ( " " )? <num_val>
<gte_comp> ::= ">=" ( " " )? <num_val>
<gt_comp> ::= ">" ( " " )? <num_val>

<num_val> ::= ( " " | "( " | "(" )? <arith_exp> ( " " | " )" | ")" )? 

<arith_exp> ::= <arith_exp> ( " " )? "+" ( " " )? <operand> 
			  | <arith_exp> ( " " )? "-" ( " " )? <operand> 
              | <operand>

<operand> ::= <operand> ( " " )? "*" ( " " )? <factor> 
	 	 | <operand> ( " " )? "/" ( " " )? <factor> 
	 	 | <operand> ( " " )? "//" ( " " )? <factor> 
		 | <operand> ( " " )? "%" ( " " )? <factor> 
		 | <factor> 

<factor> ::= "(" <arith_exp> ")" | <expontl>
       
<expontl> ::= <term> "**" <factor> 
		   | <term>

<term> ::= <id> | <literal>

<literal> ::= <bool> 
	    	| <string> 
	    	| <number> 
	    	| <list> 

<bool> ::= ( <wsc> )* "true "
	 	 | ( <wsc> )* "false "
	
<list> ::= "[" ( <wsc> )* <term_list> ( <wsc> )* "]"

<term_list> ::= <term> ( "," ( " " )? <term> )* | E
              
<string> ::= "\"" <string_char> "\""

<string_char> ::= [a-z]* <string_char> 
	   	   		| [A-Z]* <string_char> 
	  	   		| [0-9]* <string_char> 
	   	   		| ( <wht_spc> )* <string_char> 
           		| ( <symbl> )* <string_char> 
           		| E

<number> ::= <pos_num> | <neg_num>

<pos_num> ::= ( "0" |  [1-9] [0-9]* ) ( "." [0-9]+ )?

<neg_num> ::= "-" <pos_num>
	   
<id> ::= <lchar> <id_rest> " " | <uchar> <id_rest> " "

<id_rest> ::= ( ( <idchars> | "_" ) <id_rest> | <idchars> )*
	    	
<wht_spc> ::= ( <wsc> )+

<wsc> ::= " " | "\n" | "\t"
            
<idchars> ::= <uchar> | <lchar> | <digit>
             
/*		LEX		*/        
<uchar> ::= [A-Z]
 
<lchar> ::= [a-z]

<digit> ::= [0-9]

<symbl> ::= "!" 
		  | "@" 
          | "#" 
          | "$" 
          | "?" 
          | "%" 
          | "^" 
          | "&" 
          | "*" 
          | "(" 
          | ")" 
          | "_"
          | ":"
          | "."
          | ","


===========================================================
#		      TERMINAL TOKENS			  #
===========================================================


       CHARS/DIGITS
-------------------------
UCHAR ::= [A-Z]
LCHAR ::= [a-z]
DIGIT ::= [0-9]


         SYMBOLS
-------------------------
LPAREN ::= "("
RPAREN ::= ")"
LBRCKT ::= "["
RBRCKT ::= "]"
LCRLYB ::= "{"
RCRLYB ::= "}"
COLON ::= ":"
COMMA ::= ","
QUOTE ::= "\""
WHT_SPACE ::= [\s]
NEWL ::= "\n"
TAB ::= "\t"
UNSCR ::= "_"
SYMBL ::= [!@#$?]
DOT ::= "."


	KEYWORDS
-------------------------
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


    COMPARE OPERATORS
-------------------------
EQUAL ::= "=="
NOT_EQUAL ::= "!="


  AUG ASSIGN OPERATORS
-------------------------
INCR_AUGOP ::= "+="
DECR_AUGOP ::= "-="
MULT_AUGOP ::= "*="
EXPN_AUGOP ::= "**="
DIVD_AUGOP ::= "/="
INTDIVD_AUGOP ::= "//="


        ITERATION
-------------------------
INCR ::= "++"
DECR ::= "--"


     ARITH OPERATORS
-------------------------
EQL ::= "="
ADD ::= "+"
SUB ::= "-"
EXPN ::= "**"
MULT ::= "*"
INT_DIV ::= "//"
DIV ::= "/"
MOD ::= "%"


   RELATION OPERATORS
-------------------------
LTE ::= "<="
LT ::= "<"
GTE ::= ">="
GT ::= ">"


  PREFIX LOGIC OPERATORS
-------------------------


  INFIX LOGIC OPERATORS
-------------------------
LGCL_OR ::= "||"
LGCL_AND ::= "&&"


  PREFIX LOGIC OPERATORS
-------------------------
NOT ::= "!"
