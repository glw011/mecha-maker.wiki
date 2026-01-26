# Main Menu Level
> To start a new level name ```MainMenuMap``` was created. The only thing changed from the base creation of this was ```GameMode Override = MenuMode```.

## Menu Mode
> In order for the menu to actually show itself, a Blueprint Class set to ```Game Mode Base```, named ```MenuMode``` was made. The only thing changed in this file was ```Default Pawn Class = None```. This is used for all menus.

## Main Menu Screen
> The screen was made by first creating a new widget blueprint named ```MainMenu``` and dragging in 1 canvas panel, 1 vertical box, 5 buttons (named: ```Play```, ```Settings```, ```Quit```, ```Developer```, and ```IDE (Dev)```), 5 text boxes, and 2 images.

### Vertical Box
> The vertical box was anchored to the middle of the canvas panel, positioned to ```x=0 y=54``` with an alignment of ```x=0.5 y=0.5```. The size was set to ```x=513 y=712```.

### Buttons
> All five buttons were placed within the vertical box with the following constraints: ```Size = Auto```, ```Horizontal Align. = Fill```, ```Vertical Align. = Fill```, and ```Padding: Left = 100 Right = 100 Bottom = 65```. Additionally, the ```Play``` button has ```Padding: Top = 65``` so that it was not just pressed against the top of the box.

> Each button was then given the Styles: ```Normal = ChatButtonRect```, ```Hovered = ChatButtonRectHover```, ```Pressed = ChatButtonRectSelect```, each with ```Draw as = Image```.

> Each button has a text box within them with the constraints: ```Horizontal Align. = Center```, ```Vertical Align. = Center```, ```Padding: Left = 4, Right = 4, Top = 9, Bottom = 9```, ```Font: Font Family = Anta-Regular, Size = 40```. 

**To keep the documentation shorter, this particular setup will be called the ```Button Text``` setup. In the other pages this is what it will be referred to as.**

### Images
> The images used were: ```Brush = ChatMainMenu``` (set to fill the entire canvas) and ```Brush = ChatMenuLogo``` (set to top middle). Both with ```ZOrder = -1``` to allow the buttons to lie on top of them.

### Event Graph
> The ```Event Construct``` was set to show mouse cursor, set input mode UI only, and load the user settings.

> Each button was set to ```OnClicked``` remove self from parent, create (screen the button leads to) widget, and add to viewport. With the exception of ```Quit``` which was set directly to Quit Game.  

> **IMPORTANT:** The images currently being used WILL be changed before the project is deemed "complete". Currently, they are AI made as we did not want to spend the time in Photoshop this early on.
