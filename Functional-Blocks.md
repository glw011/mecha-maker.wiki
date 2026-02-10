# Pre-Setup
> Before the code blocks were made, 3 files were made: the Structure ```FCommands```, the Enumeration ```TestEnum```, and the Blueprint Class (drag-drop) ```DDO_CodeBlock```. ```FCommands``` has 2 variables, Type (tied to TestEnum) and Value (float). ```TestEnum``` has 4 Enums ```Forward```, ```Left```, ```Back```, ```Right```. ```DDO_CodeBlock``` contains only 1 variable ```BlockInstance``` connected to the Instance block.

# Creating the Code Blocks
> To create 1 drag-and-droppable code block, 2 files had to be made: 1 Widget Blueprint for the ```BlockInstance``` and 1 for the ```(Instruction)Pal```. The instance only needs to be made once, it can be used for each different instruction as long as they have the same texture. However there needs to be a new "pal" for every instruction. As of 2/4/26, 4 blocks have been made: ```MoveForward```, ```MoveBackward```, ```TurnRight```, and ```TurnLeft```.

> As of 2/4/26, both the pal and the instance of these blocks are made with only a ```SizeBox```, ```Border```, and ```TextBox```.
<img width="265" height="115" alt="Block" src="https://github.com/user-attachments/assets/a0d9a9fa-e330-424b-b0b2-13dfbe13ef26" />

### BlockInstance
> The ```BlockInstance``` has 3 variables within it:
<img width="317" height="122" alt="VariablesInstance" src="https://github.com/user-attachments/assets/fccb35db-05e2-4595-989a-108c23fbd634" />

> as well as 1 function ```GetText``` that allows the TextBox to change what it says depending on what instruction it represents:
<img width="500" height="344" alt="GetText" src="https://github.com/user-attachments/assets/4e5e26ad-1d44-47f3-9796-406d0bc923d4" />

### Block Palette (Pal)
> The ```(Instruction)Pal``` also has 3 variables in it:
<img width="327" height="103" alt="VarsPalette" src="https://github.com/user-attachments/assets/5dfede37-4468-4ce6-adc1-9bcbb4ad08d7" />

> as well as the 2 functions ```OnDragDetected``` and ```OnMouseButtonDown```:
<img width="1236" height="310" alt="OnDragDetected" src="https://github.com/user-attachments/assets/5348fe95-1c7a-4cbf-bc5d-5cdfa811b3d1" />
<img width="1201" height="415" alt="OnMouseDown" src="https://github.com/user-attachments/assets/be6dde82-8720-4e8f-8364-066c73850f6f" />

> This Pal is where the instructions are stored, so for ```MoveForward```: ```PaletteCommandType = Forward``` and ```PaletteValue = 200``` to tell the character to move forward 200 units.
