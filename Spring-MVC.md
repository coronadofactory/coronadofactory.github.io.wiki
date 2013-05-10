### Views

Page definition, top:

       <!DOCTYPE html>
       <%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
       <%@taglib uri="http://www.springframework.org/tags" prefix="spring"%>
       <%@ page session="false" %>
       <html lang="en" xmlns="http://www.w3.org/1999/xhtml">

URL definition:
`
       <spring:url value="/" htmlEscape="true"/>
`
### References
* [16. Web MVC framework](http://static.springsource.org/spring/docs/3.1.0.RELEASE/spring-framework-reference/html/mvc.html)
* [17. View technologies](http://static.springsource.org/spring/docs/3.1.0.RELEASE/spring-framework-reference/html/view.html)