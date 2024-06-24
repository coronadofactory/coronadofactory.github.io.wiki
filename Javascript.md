### Create Javascript browser button
    <div id="hola" style="display:none">
      Hola mundo
    </div>

    <script>
      var p = 'javascript:';
      var c = "void((function(d){d.getElementById('hola').style.display = 'block';})(document))";
      var h = p + encodeURIComponent(c);
   
      document.write('Drop to your browser bar:  <a href="' + h + '">Say me!</a>');
    </script>

### Documentation

* [JavaScript Tutorial](https://www.geeksforgeeks.org/javascript/)
* [Classical Inheritance in JavaScript](http://javascript.crockford.com/inheritance.html)
* [Object-orientation and inheritance in JavaScript: a comprehensive explanation](http://manuel.kiessling.net/2012/03/23/object-orientation-and-inheritance-in-javascript-a-comprehensive-explanation/)
* [JS CheatSheet](https://htmlcheatsheet.com/js/)

### Libraries
* [Garlic.js](http://garlicjs.org)
* [YUI Compressor](http://yui.github.io/yuicompressor/)