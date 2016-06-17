## Authentication
Authentication is normally handled outside of servlet and the authenticated user, if any,
is passed to the servlet in HttpServletRequest.getUserPrincipal().


### Session Based Authentication
Session based authentication may be appropriate if you're adding the tus_servlet to a web application that already uses login sessions and you want to restrict uploading to logged in users.

#### Servlet Container Authentication
In the simplest case, you're using container based authentication (e.g. tomcat-users.xml and security-constraint in web.xml) and all you need to do is make sure the servlet's url and the url of the form that calls the servlet are covered by a security-constraint.

#### Custom Programatic Authentication
Many web applications use custom authentication code and store the name of the user in a HttpSession attribute but don't make the username available in HttpServletRequest.getUserPrincipal().  In this case you may find the provided SessionAuth filter useful.  The filter stops requests from reaching the servlet when the user isn't authenticated by returning a 401 UNAUTHORIZED response. When there is an authenticated user, the filter populates the HttpServletRequest user Principal object so that the servlet knows which user is uploading. 
To use the filter, create a class that implements org.tus.filter.auth.PrincipalManager.  For example:
```java
package org.mystuff;

import javax.servlet.http.HttpSession;
import org.tus.filter.auth.PrincipalManager;

public class UserBridge implements PrincipalManager
{
    @Override
    public String getUser(HttpSession session)
    {
        return (String)session.getAttribute("USERNAME");
    }
}
```


and add the following to web.xml, replacing the value of the init-param "principalManager"  with the name of your class:
```xml
<filter>
    <filter-name>SessionAuth</filter-name>
    <filter-class>org.tus.filter.auth.SessionAuth</filter-class>
    <init-param>
        <param-name>principalManager.class</param-name>
        <param-value>org.mystuff.UserBridge</param-value>
    </init-param>
</filter>
<filter-mapping>
    <filter-name>SessionAuth</filter-name>
    <servlet-name>upload</servlet-name>
</filter-mapping>
```

