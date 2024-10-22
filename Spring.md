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

# Spring Integration
* [Appendix D. Spring Integration Samples](http://docs.spring.io/spring-integration/docs/latest-ga/reference/html/samples.html)
* [Spring Integration in 10 minutes](http://blog.springsource.org/2009/02/13/982/)
* [Spring Integration Samples](https://github.com/SpringSource/spring-integration-samples)

# Spring MVC
### Views

Page definition, top:

       <!DOCTYPE html>
       <%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
       <%@taglib uri="http://www.springframework.org/tags" prefix="spring"%>
       <%@ page session="false" %>
       <html lang="en" xmlns="http://www.w3.org/1999/xhtml">

URL definition:

       <spring:url value="/" htmlEscape="true"/>

### Multilanguage support

       <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />

### Errors

Defining for 400 error (web.xml):

	<error-page>
		<error-code>400</error-code>
		<location>/WEB-INF/views/400.jsp</location>
  	</error-page>

Defining for 404 error (web.xml):

	<error-page>
		<error-code>404</error-code>
		<location>/WEB-INF/views/404.jsp</location>
  	</error-page>

Defining for java.lang.Exception error (web.xml):

	<error-page>
		<exception-type>java.lang.Exception</exception-type>
		<location>/WEB-INF/views/500.jsp</location>
	</error-page>

### References
* [16. Web MVC framework](http://static.springsource.org/spring/docs/3.1.0.RELEASE/spring-framework-reference/html/mvc.html)
* [17. View technologies](http://static.springsource.org/spring/docs/3.1.0.RELEASE/spring-framework-reference/html/view.html)
* [Spring MVC Exception Handling Example](http://www.mkyong.com/spring-mvc/spring-mvc-exception-handling-example/)


# Create project MVC

![](https://github.com/coronadofactory/coronadofactory.github.io/blob/master/img/spring/sts4-mvc-create1.png)
![](https://github.com/coronadofactory/coronadofactory.github.io/blob/master/img/spring/sts4-mvc-create2.png)
![](https://github.com/coronadofactory/coronadofactory.github.io/blob/master/img/spring/sts4-mvc-create3.png)
![](https://github.com/coronadofactory/coronadofactory.github.io/blob/master/img/spring/sts4-mvc-create4.png)
![](https://github.com/coronadofactory/coronadofactory.github.io/blob/master/img/spring/sts4-mvc-create5.png)
![](https://github.com/coronadofactory/coronadofactory.github.io/blob/master/img/spring/sts4-mvc-create6.png)

# Create Tomcat
![](https://github.com/coronadofactory/coronadofactory.github.io/blob/master/img/spring/spring-mvc-tomcat1.png)
![](https://github.com/coronadofactory/coronadofactory.github.io/blob/master/img/spring/spring-mvc-tomcat2.png)
![](https://github.com/coronadofactory/coronadofactory.github.io/blob/master/img/spring/spring-mvc-tomcat3.png)