### Create Javascript browser button


    <div>Drop this link to  your browser bar:  <a href="#" class="drop">Edit page</a></div>

    <script>
    $(document).ready(function() {	
	var p = 'javascript:';
	var c = "void((function(d, e){d.getElementsByTagName('body')[0].dispatchEvent(new Event(e));})(document,'EDIT'))";
	var h = p + encodeURIComponent(c);

	$('.drop').attr('href', h);
	
    });

### Documentation

* [JavaScript Tutorial](https://www.geeksforgeeks.org/javascript/)
* [Classical Inheritance in JavaScript](http://javascript.crockford.com/inheritance.html)
* [Object-orientation and inheritance in JavaScript: a comprehensive explanation](http://manuel.kiessling.net/2012/03/23/object-orientation-and-inheritance-in-javascript-a-comprehensive-explanation/)
* [JS CheatSheet](https://htmlcheatsheet.com/js/)

### Libraries
* [Garlic.js](http://garlicjs.org)
* [YUI Compressor](http://yui.github.io/yuicompressor/)