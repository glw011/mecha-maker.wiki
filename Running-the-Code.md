# HUD Manager
> The ```HUD_Man_IDE``` is a basic HUD Manager that ties all of the Widget Blueprints used to make the IDE together. It also contains the "Back" button and the "Play" button with the following setups: 
<img width="665" height="206" alt="DeleteBlock" src="https://github.com/user-attachments/assets/4aa75153-abd4-4d23-9bac-e1992057145b" />
<img width="1405" height="288" alt="Play" src="https://github.com/user-attachments/assets/f8620eed-9f06-410a-961a-4bfb291f739d" />

# Program Area
> One of the blueprints the HUD Manager contains is ```ProgramArea```. This only consists of 1 vertical box, but it holds the logic that drops the block into it and gets all of the commands. To do this it has 2 variables and 4 fucntions: 
<img width="323" height="72" alt="Vars" src="https://github.com/user-attachments/assets/f20328df-9315-47db-ba4f-323f37aa0b3e" />
<img width="1134" height="491" alt="GetCommands" src="https://github.com/user-attachments/assets/abab7df4-745d-4113-ac69-274448c9ecba" />
<img width="977" height="375" alt="OnDragOver" src="https://github.com/user-attachments/assets/2fa4dcbf-7284-4ff5-b441-fb725fa04ed1" />
<img width="884" height="346" alt="OnDrop" src="https://github.com/user-attachments/assets/bedb3b5a-847d-4e98-bf2a-6cb122038f81" />
<img width="1305" height="475" alt="RemoveBlock" src="https://github.com/user-attachments/assets/6e62f675-453f-4ce5-8146-37dec59dd40d" />

# Moving the Character
> Once the "Play" button is clicked, the commands are sent to the Character where the actual movement and execution happens. To do this 8 variables had to be made:
<img width="360" height="231" alt="Variables" src="https://github.com/user-attachments/assets/42155305-b2d2-4ebd-8746-24abf1077b84" />

> As well as 6 functions (3 are not shown as they are the same setup as ```MoveForward```): 
<img width="1358" height="661" alt="ExecuteCommand" src="https://github.com/user-attachments/assets/8a16022e-c7df-473e-8a7e-4f29e49550b7" />
<img width="1125" height="497" alt="StartExecution" src="https://github.com/user-attachments/assets/086097f4-c397-4dad-8f06-b6ba6fdd5d52" />
<img width="769" height="295" alt="MoveForward" src="https://github.com/user-attachments/assets/79163527-9157-4f49-8ef3-15a5e7e55516" />

> Once it gets to "StartMoveForward", "StartTurnLeft", etc... it switches to the main event graph of the Character and runs the respective command (Backward and TurnRight are the same as Forward and TurnLeft, the values are just reversed):
<img width="1116" height="411" alt="MoveForwardCode" src="https://github.com/user-attachments/assets/d4ed0f43-03e8-4864-a2d0-702411cde483" />
<img width="1413" height="416" alt="TurnLeft" src="https://github.com/user-attachments/assets/f7c45569-cf3e-42fd-b59a-6e061c212f96" />

