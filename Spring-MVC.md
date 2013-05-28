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