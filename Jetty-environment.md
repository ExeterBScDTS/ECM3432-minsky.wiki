## JETTY_BASE

The configuration described here assumes the web application is deployed using a WAR file installed in a JETTY_BASE directory, not the default JETTY_HOME

```
minsky-base/
    etc/
        realm.properties  - auth
        test-realm.xml  - auth
    jetty/
    lib/
        ext/
    logs/
    resources/
    start.d/
        console-capture.ini
        deploy.ini
        http.ini
        jsp.ini
        myapp.ini  - auth
    webapps/
        minskyOne-0.2.war
        minskyOne-0.2.xml
```

Can't gte JDBC auth to work.  Try this https://www.eclipse.org/jetty/documentation/current/jaas-support.html