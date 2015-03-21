So, as you might have seen, CoalaOs comes with a hardcoded Browser.
Sadly it cannot excecute javascript, html5, php or any other fancy stuff.

Its pretty much just a basic html interpreter, made with the [htmlLoad](https://community.bistudio.com/wiki/htmlLoad) command.

To give you an example of a working page, this is how I made the standart homepage:

```html
<html>

	<head>
		<meta http-equiv="Content-Type" content="text/html; charset=windows-1250">
		<!--<title></title>-->
	</head>

	<body bgcolor="#FFFFFF">
		<a name="Main"></a>
		
		<p align="center">
			<img src="Legion3.jpg" width="300" height="300">
		</p>
		
		<p align="center">
			Legion HQ Server<br>
			<!--<a href="Molos.html">Hotzone landing - Spotrep</a>-->
		</p>
	</body>

</html>
```