# **_Generalized Code-Block Blueprint_**
<img width="1024" height="1356" alt="image" src="https://github.com/user-attachments/assets/8202fa58-0135-44de-93df-f27898dfde57" />

# Block Backend

### _Namespace CodeBlocks_

```
namespace CodeBlocks {
     enum class BlockType {
           NONE,
           MAIN,
           ASSIGNMENT,
           FUN_DEF,
           WHILE_LOOP,
           FOR_LOOP,
           FOR_EA_LOOP,
           IF_ELSE_STMT,
           IF_STMT,
           BINRY_EXPR,
           UNARY_EXPR,
           PRE_UNARY_EXPR,
           OPERATOR,
           OPERAND,
           CONST_REF,
           VAR_REF,
           FUN_CALL,
           RETURN_STMT,
           ARG_LIST,
           DATA
     };


     // basic data types supported by Appl
     enum class BasicDataType {
           BOOLN,
           INTGR,
           FLOAT
     };

     // derived data types supported by Appl 
     enum class DerivDataType {
           ARRAY
     };
}
```

### _Block_ Class

##### Instanced Attributes
* ```enum BlockType BlkType```
* ```FString ContentStr```
* ```int SlotCount```
* ```BlockSlot[SlotCount] BlkSlots```

ContentStr is a formatted string and has a number of variables equal to SlotCount.

SlotCount is an int representing the number of 'slots' (or children) this block has in total.

Each variable making up the FString ContentStr maps directly to a BlockSlot contained in the BlkSlots array.



- e.g.: 



    _if..._ 


         ContentStr = fstring("for each {%s} in {%s} {%s}, Id, Target, CodeBlk"); 



    _then..._ 



        Id = BlkSlots[0].ChildSlot.getContentStr();
        Target = BlkSlots[1].ChildSlot.getContentStr();
        CodeBlk = BlkSlots[2].ChildSlot.getContentStr();
   
The BlkSlots array allows easier implementation on the backend of the logic users will use to adjust the slot a block was dropped into by selecting it from its current slot and moving it to any of the other slots in BlkSlots (if it was accidentally dropped into the wrong slot).
 
On the actual backend, this move would just require:
- ```Block.rmBlockFromSlot(int index);``` 
- Method calling: ```BlkSlots[index].clearChildSlot()```
- ```Block.addBlockToSlot(Block childBlock, int index)```
- Method handling call to trigger onDropInto() blueprint method and calls: ```BlkSlots[index].setChildSlot(Block childBlock)```

##### Methods
* ```virtual Block.getContentStr()``` 
Builds Block’s ContentStr by recursively descending/expanding its child nodes and getting their respective ContentStr strings to be used for constructing the parent’s ```Block.ContentStr;``` 

     i.e. something like…
     ``` 
     for(int i=0; i<Block.BlkSlots.length; i++){ 
          Block.BlkSlots[i].getContentStr();
     }    
     ```


### _BlockSlot_ class

##### Instanced Attributes
* ```enum BlockType[n] ChildTypes```
* ```Block ChildSlot```
* Any req'd drag/drop logic

ChildTypes is an array containing ‘n’ BlockType enumerations (where n >= 1), and each element defines an allowed Block type that can be placed within its ChildSlot. 

ChildSlot stores a reference to a Block instance that is dropped into the BlockSlot. It is initially null/none but updated via method when a drop event occurs. 
     i.e. something like…
     ```
     def onDropIntoSlot(Block draggedBlock){
          if(draggedBlock.BlkType == any(ChildTypes)){
               BlockSlot.setChildSlot(draggedBlock);
          }
          else{ <DO_NOTHING> }
     }

##### Methods:
* ```getChildSlot()```
* ```setChildSlot()```
* ```clearChildSlot()```


### _MainBlock_ Class
```class MainBlock : Block```
	
##### Instanced Attributes:
* ```String SlotStr```
* ```String EndStr```
* ```String ProgramStr```

Just like there is 1 'main()' function containing a program's instructions, the MainBlock class is the backend equivalent of main block/window which has blocks dragged into it and is the user’s representation of the program the robot will execute. On the backend, this is the MainBlock class, which inherits from the Block class, and serves as the root node of the program tree once parsing begins. 

There are a few key differences between it and the Block class, one is the addition of two String attributes: one named SlotStr, which is simply "{%s}", the other is EndStr and defined as "}". 

Another is MainBlock will use ProgramStr rather than the ContentStr used by the Block class. ProgramStr is initially defined to be "main()\{" and remains unchanged until immediately prior to parsing. String ProgramStr is also handled slightly differently because of the dynamic number of slots it can contain, but just be aware of that for now.

MainBlock logic works same as Block for the most part, but uses linked-list for MainBlock.BlkSlots and MainBlock.SlotCount dynamically adjusts as blocks are added/removed, allowing for program to contain any number of child blocks. 

Because MainBlock.BlockSlots will use linked-list data structure, it should not be hard to implement behavior allowing users to adjust sequential ordering of blocks by just adjusting their links as blocks are moved/dropped before, after, or between other blocks (and other things like that). 

### Control Flow
Once user clicks button to execute code, first* the string MainBlock.SlotStr is appended to MainBlock.ProgramStr a number of times equal to MainBlock.SlotCount (e.g. if SlotCount=3... pre-loop: ProgramStr = "main()\{", post-loop: ProgramStr = "main()\{{%s}{%s}{%s}"). 
* (if MainBlock.BlkSlots is dynamic array rather than linked list, before anything it must be iterated through and copied to static array to ensure BlkSlots contains no instances of BlockSlot objects with empty/null ChildSlot attributes)

Next, the program tree walk using recursive descent is started by iterating through the elements of MainBlock.BlkSlots one at a time, assembling/formatting each Block's ContentStr (to use as that block's '%s' variable formatting MainBlock.ProgramStr) by iterating through their children and for each child also iterating through all its children and so on, expanding out all the children, grandchildren, etc. of that Block until eventually reaching a lead node (one of the terminal tokens). Once all child ContentStr are formatted, the original block at MainBlock.BlkSlots[0] can format its variable which will replace the first '{%s}' added to MainBlock.ProgramStr. This process then repeats for all the Block elements contained in MainBlock.BlkSlots and afterwards MainBlock.ProgramStr is formatted using the ContentStr of its immediate children (which will contain all the ContentStr of its grandchildren, great-grandchildren, etc.). Then finally MainBlock.EndStr is appended to MainBlock.ProgramStr, and then that final ProgramStr is passed to the parser to compile/execute.

