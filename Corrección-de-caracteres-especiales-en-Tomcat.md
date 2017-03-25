Cuando se envían caracteres especiales de una vista al controlador, es probable que no se respeten a pesar de tener la codificación de la página JSP con UTF-8 `<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>`, ni haciendo un setCharacterEncoding en el controlador `request.setCharacterEncoding("UTF-8");`.

En este caso hay que hacer una configuración en Tomcat (En este caso Tomcat 7):

1. En server.xml de Tomcat, colocar `URIEncoding="UTF-8"` en las etiquetas `<Connector>`.
2. En el web.xml del proyecto, colocar el siguiente filtro antes que cualquier otro:

 ```
  <filter>
    <filter-name>Character Encoding Filter</filter-name>
    <filter-class>org.apache.catalina.filters.SetCharacterEncodingFilter</filter-class>
    <init-param>
      <param-name>encoding</param-name>
      <param-value>UTF-8</param-value>
    </init-param>
  </filter>
  <filter-mapping>
    <filter-name>Character Encoding Filter</filter-name>
    <url-pattern>/*</url-pattern>
  </filter-mapping>
 ```