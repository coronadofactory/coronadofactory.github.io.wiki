## Programming Java
* [High Performance Services using Java](https://www.oracle.com/java/technologies/java-performance.html)
* [Cheat Sheets for Java Developers](https://www.jrebel.com/blog/java-cheat-sheets)
* [Spring Framework](https://spring.io/)
* [Spring 2GX](https://spring.io/blog/2012/09/12/spring-2gx-2012-call-for-speakers)


### Actualización de Java para compatibilidad con los Web Services de Hacienda 

Soluciona el error 

            java.io.IOException: Got PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid     certification path to requested target while opening stream from


1. Instalar nueva version de Java

           cd /directorio-de-descarga
           curl -LO https://corretto.aws/downloads/latest/amazon-corretto-21-x64-linux-jdk.tar.gz
           cd /usr/java
           tar -xzf /directorio-de-descarga/amazon-corretto-21-x64-linux-jdk.tar.gz

2. Instalar nueva version de las librerías de Web Services

           mkdir /usr/java/jaxws
           cd /usr/java/jaxws
           curl -LO https://repo1.maven.org/maven2/com/sun/xml/ws/jaxws-api/2.3.3/jaxws-api-2.3.3.jar
           curl -LO https://repo1.maven.org/maven2/com/sun/xml/ws/jaxws-rt/2.3.3/jaxws-rt-2.3.3.jar
           curl -LO https://repo1.maven.org/maven2/jakarta/xml/bind/jakarta.xml.bind-api/3.0.1/jakarta.xml.bind-api-3.0.1.jar
           curl -LO https://repo1.maven.org/maven2/org/glassfish/jaxb/jaxb-runtime/3.0.2/jaxb-runtime-3.0.2.jar
           curl -LO https://repo1.maven.org/maven2/com/sun/istack/istack-commons-runtime/3.0.12/istack-commons-runtime-3.0.12.jar
           curl -LO https://repo1.maven.org/maven2/com/fasterxml/woodstox/woodstox-core/6.4.2/woodstox-core-6.4.2.jar
           curl -LO https://repo1.maven.org/maven2/org/jvnet/staxex/stax-ex/1.8/stax-ex-1.8.jar

3. Apuntar el JAVA_HOME y Classpath contra estas librerías

Si tienes mas problemas, puedes eliminar el optimizer

-Dcom.sun.xml.bind.v2.bytecode.ClassTailor.noOptimize=true



