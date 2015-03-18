First of all, you need to know the Name for your program.
Lets call our testprogram "**Chatty**".

Now, in the Programs Folder create a new SQF file called "CoalaOs**Chatty**.sqf".
Open it and add the following code:

```javascript
_processId = _this select 1;
_fileName = _this select 2;

fncoala_startChatty = 
{
	//gets called when program is started
	_width = 40;
	_height = 25;
	_programWindow = [0,0,_width,_height, _fileName] call fnCoala_DrawWindow;
	[_programWindow select 0, _processId, "processID"] call fnCoala_addVariableToControl;
};

fncoala_stopChatty = 
{
	//gets called when program is closed
};
call fncoala_startChatty;
```
Note, that the methods have to be called like this (fncoala_start**Chatty** and fncoala_stop**Chatty**), so CoalaOs knows the start and endname of your program.

The CoalaOs will call "[parameters, processid, filename] execVM 'CoalaOsChatty.sqf'" once you open it in the Explorer.

This will result in calling fncoala_startChatty. Now you can write your code in this method.

If you need to do any cleanup, use the fncoala_stopChatty method.
Once your program is closed, CoalaOs will take care of removing all the RSC's you created, so you only need to clean stuff like Vehicles you spawned etc.

***

Now, you need to tell CoalaOs, that your program exists.
To do so, open the "CoalaOsFileStructure.sqf".

In the "coala_FileSystem" Array, we declerate the filesystem of the OS.
This means, that you have to **add your program to this array**.

In our example, this would do the job.
```Javascript
coala_FileSystem = [
	["C:", 0, 0, [1], 1],
	["Chatty.exe", 1, 0, [], 0, "CoalaOs\Programs\CoalaOsChatty.sqf", "exe", "Chatty"]
];
```

In Detail:
* "Chatty.exe", -> The displayed filename
* 1, -> File Id
* 0, -> Parent Folder Id
* [], -> Child files
* 0, -> Is a Folder
* "CoalaOs\Programs\CoalaOsChatty.sqf", -> Filepath to your sourcecode
* "exe", -> Filetype (to display correct icon)
* "Chatty" -> The XYZ for the coalaos_startXYZ and coalaos_stopXYZ
