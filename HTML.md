### References

* [HTML5 Wallpapers](http://html5-showcase.com/html5-wallpaper/)
* [HyperText Markup Language 5 Cheatsheat #infographic](http://hosting.ber-art.nl/html5-cheatsheat/)
* [An Introduction to HTML5 Application Building Features](http://www.inserthtml.com/2012/07/html5-app/#)
* [Cookies](http://cookiecuttr.com)

### Support Spanish character
Just include the following meta in the `<header>` section:

     <meta http-equiv="Content-Type" content="text/html; charset=utf-8">

### Images
To avoid image not found:

    <img src="..." onError="OnErrorImage(this);">

    function OnErrorImage(img){
        img.src     = "http://image to set when error";
        img.onerror = ""; 
        return true; 
     }