### Documentation
* [JavaScript in Plain English](https://javascript.plainenglish.io/)
* [Master JavaScript Map: Tips, Tricks & Examples](https://javascript.plainenglish.io/master-javascript-map-tips-tricks-real-world-examples-9e8c56c25d8a)
* [7 JavaScript Patterns Senior Developers Use](https://javascript.plainenglish.io/7-javascript-patterns-senior-developers-use-that-juniors-miss-completely-d7515615eefa)
* [Advanced Concurrency Patterns in JS](https://medium.com/@artemkhrenov/advanced-concurrency-patterns-in-javascript-semaphore-mutex-read-write-lock-deadlock-prevention-79e8bffb5b81)
* [JavaScript Tutorial](https://www.geeksforgeeks.org/javascript/)
* [Classical Inheritance in JavaScript](http://javascript.crockford.com/inheritance.html)
* [Object-orientation and inheritance in JavaScript: a comprehensive explanation](http://manuel.kiessling.net/2012/03/23/object-orientation-and-inheritance-in-javascript-a-comprehensive-explanation/)
* [JS CheatSheet](https://htmlcheatsheet.com/js/)
* [Why JavaScript is the Future of Programming](https://www.pinterest.com/pin/499336677410414068/)
* [JavaScript for impatient programmers](https://exploringjs.com/impatient-js/toc.html)
* [asynchronous JS cheatsheet](https://raw.githubusercontent.com/frontarm/async-javascript-cheatsheet/0fc4ce398819501062a9be311d1fcf35ececa00c/async-cheatsheet.png)
* [JavaScript. The Right Way](http://jstherightway.org)
* [Classical Inheritance in JavaScript](http://javascript.crockford.com/inheritance.html)
* [Object-orientation and inheritance in JavaScript: a comprehensive explanation](http://manuel.kiessling.net/2012/03/23/object-orientation-and-inheritance-in-javascript-a-comprehensive-explanation/)
* [JavaScript Garden](http://bonsaiden.github.io/JavaScript-Garden/)
* [Natively Format JavaScript Dates and Times](https://elijahmanor.com/format-js-dates-and-times)

## Factory frameworks
* [jQuery.com](https://jquery.com)
* [RequireJS.js](http://requirejs.org)

## Factory Libraries
* [Garlic.js](http://garlicjs.org)
* [YUI Compressor](http://yui.github.io/yuicompressor/)
* [http://www.jcryption.org](jCryption)


### Load script for cookie consent

    <script type="text/plain" data-cookieconsent="statistics">
       const script = document.createElement('script');
       script.src = 'https://www.googletagmanager.com/gtag/js?id='+TAG;

       script.onload = e => {
          window.dataLayer = window.dataLayer || [];
          function gtag(){dataLayer.push(arguments);}
          gtag('js', new Date());
          gtag('config', TAG);
       }

       document.body.appendChild(script);
    </script>

    <script>
      const content = document.querySelector('script[type="text/plain"][data-cookieconsent*="statistics"]');
      const newScript = document.createElement('script');
      newScript.type = 'text/javascript';
      newScript.appendChild(document.createTextNode(content.textContent));
      document.head.appendChild(newScript);
    </script>

¡
### Templates

[Template Literals](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals)


### Create Javascript browser button

    <script>
       $(document).ready(function() {	
          var p = 'javascript:';
          var c = "void((function(d, e){d.getElementsByTagName('body')[0].dispatchEvent(new Event(e));})(document,'EDIT'))";
          var h = p + encodeURIComponent(c);

         document.write('Drop to your browser bar:  <a href="' + h + '">Edit me!</a>';
	  
       });
    </script>

### Create hidden iframe

	var iframe = document.createElement('iframe');
	iframe.src='url';
	iframe.height='0';
	iframe.width='0';
	document.body.appendChild(iframe);


### Window location

 

	document.write('url: ' + window.location.protocol + '//' + window.location.hostname + window.location.pathname + window.location.search);
	document.write('protocol: '+window.location.protocol);
	document.write('hostname: '+window.location.hostname);
	document.write('pathname: '+window.location.pathname);
	document.write('search: '+window.location.search);
	document.write('hash: '+window.location.hash);
	document.write('context path: '+window.location.pathname.split('/')[1]);

## Check type

     if (typeof criterium === 'string') {
     if (typeof criterium === 'object') {
     if (Object.prototype.toString.call(criterium) === '[object Array]')

	
### Base 64

	document.write(window.btoa(unescape(encodeURIComponent( "/pepe/pepá.html" ))));
	document.write(decodeURIComponent(escape(window.atob("L3BlcGUvcGVww6EuaHRtbA=="))));


## Browser detect

* [Browser detect](https://www.quirksmode.org/js/detect.html)

