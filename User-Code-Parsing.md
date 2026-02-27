# **_Control Flow_**
<img width="820" height="1051" alt="parsingcontrolflow" src="https://github.com/user-attachments/assets/6b8a88db-1179-49d2-aa3a-5a1d6e728562" />

# _Parsing Pipeline_
Once the button executing code is clicked within Unreal, the parsing process begins...
##### Code Block Pre-Parsing
When a user writes a program using Code-Blocks within the IDE, the blocks must be parsed based on the inherent structure of the blocks and a string created containing the equivalent code logic as text. This is handled by the block backend, which recursively builds these equivalent code strings for the children nested within each block before combining those strings according to the logic defined for that type of block. That block's resulting string is then used to construct its parent's string until the root program string is built containing the user's program logic as text code (further detailed in Block Backend docs).
##### Text Parsing
1. Program string is given to the ApplParser plugin within Unreal
2. Plugin tokenizes program string using the ApplLang module containing the defined APPL grammar
3. The ApplLang module of the plugin then parses the tokenized string and builds the Abstract Syntax Tree that will be used by the interpreter
4. The interpreter then begins traversing the AST, performing operations as needed and passing terminal calls to the plugin's RobotInterface as they are encountered
5. As RobotInterface is passed terminal calls, it makes those calls to the Blueprint Functions/Events, passing along with the other parameters passed to it from the interpreter
6. These Blueprint Functions/Events used as terminal calls are the functions within Unreal which have been implemented to manipulate the robot within the current level



##### Syntax Errors
Any syntax errors are encountered during parsing, the line number, token and context are recorded and returned to the IDE so that it can be provided to the user as feedback to correct the code
## _Parsing Flowchart_
<img width="1200" height="725" alt="ParsingPipeling" src="https://github.com/user-attachments/assets/5492a9c1-62e3-423f-b019-05b3170777d2" />

# Abstract Syntax Tree
##### Appl Code Input
Here is an example snippet of Appl code which consists of a 'function definition' that contains a nested 'if statement' within a 'for loop' followed by a return statement. The snippet ends with a simple call to the function 'foo' which was just defined.
```
def foo(param1, param2){
    for(i=0; i<param2; i++){
        if(i != 1){
            param1 *= 10;
        }
    }
    return param1;
}

foo(5, 10);
```

##### Resulting AST
Here is the resulting AST produced by the parser, which is now ready to be traversed by the interpreter.
   
<img width="1473" height="1456" alt="Screenshot from 2026-02-27 00-31-55" src="https://github.com/user-attachments/assets/376b8933-6b68-4b56-853c-bfebdba17b27" />

