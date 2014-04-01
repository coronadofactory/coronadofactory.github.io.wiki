### Instalation

Un zip software in directory. (Includes subfolder in package)

      unzip liferay.....zip

### Virtual host apache configuration
In apache conf:

      ProxyPass / http://localhost:8080/

In Site Settings --> Site URL --> Public Pages set the name of the host

### Configuration: portal-ext.properties

     # For refresh layouts without portlets
     browser.cache.disabled=true

### Interesting variables in Velocity

      <table>
		
      #foreach( $header in $request.HeaderNames )
        <tr><td>$header:</td><td>$request.getHeader($header)</td></tr>
      #end
      <tr><td>liferay_toggle_controls</td><td>$liferay_toggle_controls</td></tr>
      <tr><td>liferay_dockbar_pinned</td><td>$liferay_dockbar_pinned</td></tr>
      <tr><td>home_url</td><td>$home_url</td></tr>
      <tr><td>language_id</td><td>$language_id</td></tr>
      <tr><td>w3c_language_id</td><td>$w3c_language_id</td></tr>
      <tr><td>user_login_ip</td><td>$user_login_ip</td></tr>
      <tr><td>is_signed_in</td><td>$is_signed_in</td></tr>
      <tr><td>the_year</td><td>$the_year</td></tr>

      </table>
	
### Interesting variables in Portlet

     // Portlet id
     ThemeDisplay themeDisplay= (ThemeDisplay)request.getAttribute(WebKeys.THEME_DISPLAY);
     PortletDisplay portletDisplay= themeDisplay.getPortletDisplay();
     System.out.println("portletDisplay.getId():"+portletDisplay.getId());

     // Theme name
     ThemeDisplay themeDisplay= (ThemeDisplay)request.getAttribute(WebKeys.THEME_DISPLAY);
     System.out.println("themeDisplay.getThemeId():"+themeDisplay.getThemeId());

      // Layout name
     Layout layout = (Layout)request.getAttribute(WebKeys.LAYOUT);
     LayoutTypePortlet layoutType = (LayoutTypePortlet)layout.getLayoutType();
     System.out.println("layoutType.getLayoutTemplateId():"+layoutType.getLayoutTemplateId());	
  
     // Get current language
     System.out.println(PortalUtil.getHttpServletRequest(request).getLocale().getLanguage());


### Behaviour depending on host

    #set( $header = "x-forwarded-host" )
    #set( $host = $request.getHeader($header) )			


### Create meta tags

     #set( $description = $layout.getDescription($language_id,true) )			
     #set( $keywords = $layout.getKeywords($language_id,true) )			

     <META name="Description" content="$description">
     <META name="Keywords" content="$keywords">

### Get user agent

     #set ($user_agent = $request.getHeader("user-agent"))

### Create custom site variables

     $page.getGroup().getExpandoBridge().getAttribute("ganalytics")


### Portlet Conf
* [Liferay Configuration Mode](http://skzine.net/info/index.php?option=com_content&view=article&id=70:liferay-configuration-mode&catid=65:liferay-portlet-development&Itemid=41)
* [Add Config Page to Plugin Portlet](http://www.liferay.com/community/wiki/-/wiki/Main/Add+Config+Page+to+Plugin+Portlet)

### Theme API
* [Html Util class](http://docs.liferay.com/portal/6.1/javadocs/com/liferay/portal/kernel/util/HtmlUtil.html)
* [Http Util class](http://docs.liferay.com/portal/6.1/javadocs/com/liferay/portal/kernel/util/HttpUtil.html)

### Portlet API
* [Liferay developer guide](http://docs.liferay.com/portal/6.1/official/liferay-developer-guide-6.0.pdf)
* [Liferay portlet development](http://liferay-book.googlecode.com/files/liferay-portlet-development.pdf)
* [Portal Util class](http://docs.liferay.com/portal/6.0/javadocs/com/liferay/portal/util/PortalUtil.html)

### Portlet Sample
* [Creating Portlets using Java Server Faces 2 and Liferay](http://www.hascode.com/2011/07/creating-portlets-with-java-server-faces-2-and-liferay/)

### Velocity
* [Access Objects from Velocity](http://www.liferay.com/community/wiki/-/wiki/Main/Access+Objects+from+Velocity)
* [Custom Velocity Variables](http://www.liferay.com/community/wiki/-/wiki/Main/Custom+Velocity+Variables)
* [VelocityStruts User Guide](http://velocity.apache.org/tools/devel/struts/userguide.html)