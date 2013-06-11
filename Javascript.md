### Create Javascript browser buttons
    <div id="hola" style="display:none">
      Hola mundo
    </div>

    <script>
      var p = 'javascript:';
      var c = "void((function(d){d.getElementById('hola').style.display = 'block';})(document))";
      var h = p+encodeURIComponent(c);
   
      document.write('Drop to your browser bar:  <a href="' + h + '">Say me hello</a>');
    </script>