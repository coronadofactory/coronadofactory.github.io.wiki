# Configuration

### Using files properties depending on context:

For .war name:

     <context:property-placeholder properties-ref="props" />
     <util:properties id="props" location="classpath:/META-INF#{servletContext.contextPath}.properties"/>

### Import file in classpath:

     <beans:import resource="classpath*:/META-INF/spring/application-context.xml" />


Inspired by :
* [4. The IoC container](http://static.springsource.org/spring/docs/3.1.x/spring-framework-reference/html/beans.html#beans-factory-xml-import)
* [Inject a file resource into Spring bean](http://stackoverflow.com/questions/7280115/inject-a-file-resource-into-spring-bean)
* [Spring loading application.properties based on tomcat servlet contect definition](http://stackoverflow.com/questions/11735526/spring-loading-application-properties-based-on-tomcat-servlet-contect-definition)
* [Using context:property-placeholder location with Spring EL](http://stackoverflow.com/questions/6900259/using-contextproperty-placeholder-location-with-spring-el)
* [Is there a built-in Spring environment variable for the web context root?](http://stackoverflow.com/questions/6931585/is-there-a-built-in-spring-environment-variable-for-the-web-context-root)
* [Elegant ways to separate configuration from WAR in Tomcat](http://stackoverflow.com/questions/1719857/elegant-ways-to-separate-configuration-from-war-in-tomcat)

### Using resources
* [Spring Resource Loader With GetResource() Example](http://www.mkyong.com/spring/spring-resource-loader-with-getresource-example/)