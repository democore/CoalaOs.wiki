So, lets say that you have created your program and want to add custom UI to it.

Its pretty straight foreward:

```Javascript
fncoala_startChatty = 
{
	//Declare width and height
	_width = 40;
	_height = 25;
	//create the window
	_programWindow = [0,0,_width,_height, _fileName] call fnCoala_DrawWindow;
	//add the process id to the window, so the coalaOs knows which processId belongs to the Window
	[_programWindow select 0, _processId, "processID"] call fnCoala_addVariableToControl;
	
	_textInput = ["RscEdit", "Test", 0,0,0,0] call addCtrl;
	[_programWindow select 0, _textInput, [1, _height - (2 + 1.5), _width - 6, 1.5]] call fnCoala_addControlToWindow;
};
```

This would create a window and add a "RscEdit" to it. 

***


This adds "RscEdit" (Text Input) to the Screen with the Text "Test" written in it. The x,y,w,h don't matter, because we set these, when we add the rsc to the window.

Available controls are listed [here](https://community.bistudio.com/wiki/ctrlCreate/classnames).

The returned variable is the created control.
```Javascript
_textInput = ["RscEdit", "Test", 0,0,0,0] call addCtrl;
```


***

But in order to add this rsc to our window, we have to call this line:
```Javascript
[_programWindow select 0, _textInput, [1, _height - (2 + 1.5), _width - 6, 1.5]] call fnCoala_addControlToWindow;
```
Here we set the x, y, w, h relative to the given window.