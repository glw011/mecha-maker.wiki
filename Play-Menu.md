## Play Menu Screen
> This screen was made by first creating a new widget blueprint named ```PlayMenu``` and dragging out 1 canvas panel, 1 horizontal box, 1 vertical box, 5 buttons (```Puzzles```, ```Time Trials```, ```Sandbox```, ```Robot Config```, and ```Back```), 5 text boxes, and 1 image.

### Horizontal Box
> The horizontal box was anchored to the Top Middle of the canvas panel with the constraints: ```Pos. X = 0, Pos. Y = 95```, ```Size X = 1000, Size Y = 175```, ```Align. X = 0.5, Align. Y = 0```.

> A text box ```Play``` was placed inside this with the constraints: ```Size = Fill```, ```Horiz. Align. = Center, Vert. Align. = Center```, ```Font: Font Family = Anta-Regular, Size = 110```

### Vertical Box
> Anchored to the center with the constraints: **```Pos. X = 0, Pos. Y = 0```, ```Size X = 500, Size Y = 600```, ```Alignment: X = 0.5, Y = 0.5``` (This will be called the ```Vert. Box``` in other pages).**

### Buttons
> The ```Puzzles, Time Trials, Sandbox, and Robot Config``` buttons were place within the Vertical Box, given ```Button Styles``` (see Main Menu page) and given the following the constraints: ```Size = Auto```, ```Horz. Align. = Fill, Vert. Align. = Fill```, ```Padding: Left = 100, Right = 100, Top = 0, Bottom = 50``` with the ```Puzzles``` button give an additional ```Padding: Top = 50```.

> Each button has the ```Button Text``` (see Main Menu page) with their respective names.

> The ```Back``` button was anchored to the bottom left corner of the screen and given the constraints: ```Pos. X = 0, Y = 0```, ```Size X = 150, Y = 150```, and ```Align. X = 0, Y = 1```. It was also given the style ```BackWhite``` for all three states with ```Draw As = image```. This setup will be referred to as the ```Back``` setup in other pages.

### Image
> The image ```ChatPlayBackground``` was set to fill the entire canvas. (Will be changed before project is finished)