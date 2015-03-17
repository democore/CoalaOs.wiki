First of all, you need to know the Name for your program.
Lets call our testprogram "Chatty".

Now, in the Programs Folder create a new SQF file called "CoalaOsChatty.sqf".
Open it and add the following code:

```javascript
_processId = _this select 1;
_fileName = _this select 2;

fncoala_startChatty = 
{

};

fncoala_stopChatty = 
{

};
call fncoala_startChatty;
```

The CoalaOs will call "[parameters, processid, filename] execVM 'CoalaOsChatty.sqf'" once you open it in the Explorer.

This will result in calling fncoala_startChatty. Now you can write your code in this method.

If you need to do any cleanup, use the fncoala_stopChatty method.