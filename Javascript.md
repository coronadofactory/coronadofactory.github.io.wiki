### Create Javascript browser buttons
     <div id="hola" style="display:none">
       Hola mundo
     </div>

     <script>
       var p = 'javascript:';
       var c = "void((function(d{d.getElementById('hola').style.display = 'block';})(document))";
       document.write(p+encodeURIComponent(c));
     </script>