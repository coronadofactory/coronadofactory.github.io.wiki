### To use files variables as name of .war file:

     <context:property-placeholder properties-ref="props" />
     <util:properties id="props" location="classpath:/META-INF#{servletContext.contextPath}.properties"/>
