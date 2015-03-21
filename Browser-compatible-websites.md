So, as you might have seen, CoalaOs comes with a hardcoded Browser.
Sadly it cannot excecute javascript, html5, php or any other fancy stuff.

Its pretty much just a basic html interpreter, made with the [htmlLoad](https://community.bistudio.com/wiki/htmlLoad) command.

To give you an example of a working page, this is how I made the standart homepage:

```html
<html>

	<head>
		<meta http-equiv="Content-Type" content="text/html; charset=windows-1250">
	</head>

	<body bgcolor="#FFFFFF">
		<a name="Main"></a>
		
		<p align="center">
			<img src="Legion3.jpg" width="300" height="300">
		</p>
		
		<p align="center">
			Legion HQ Server<br>
			<a href="any.html">Link to another page!</a>
		</p>
	</body>

</html>
```

You can use images, href's and other basic html stuff. I did not test css, so no Idea if it works but I don't think so.

While I did some tests on the html capacities, I discovered that the compelte browser goes blank, one your page exceeds the limits of the Window. So keep it in mind if that happens.