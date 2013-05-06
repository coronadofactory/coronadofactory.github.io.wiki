### To use files variables as name of .war file:

     <context:property-placeholder properties-ref="props" />
     <util:properties id="props" location="classpath:/META-INF#{servletContext.contextPath}.properties"/>

Inspired by :
* [Spring loading application.properties based on tomcat servlet contect definition](http://stackoverflow.com/questions/11735526/spring-loading-application-properties-based-on-tomcat-servlet-contect-definition)