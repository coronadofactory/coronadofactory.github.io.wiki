### Using files properties depending on context:

For .war name:

     <context:property-placeholder properties-ref="props" />
     <util:properties id="props" location="classpath:/META-INF#{servletContext.contextPath}.properties"/>

Inspired by :
* [Spring loading application.properties based on tomcat servlet contect definition](http://stackoverflow.com/questions/11735526/spring-loading-application-properties-based-on-tomcat-servlet-contect-definition)
* [Using context:property-placeholder location with Spring EL](http://stackoverflow.com/questions/6900259/using-contextproperty-placeholder-location-with-spring-el)
* [Is there a built-in Spring environment variable for the web context root?](http://stackoverflow.com/questions/6931585/is-there-a-built-in-spring-environment-variable-for-the-web-context-root)
* [Elegant ways to separate configuration from WAR in Tomcat](http://stackoverflow.com/questions/1719857/elegant-ways-to-separate-configuration-from-war-in-tomcat)