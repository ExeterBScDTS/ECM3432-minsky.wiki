## JETTY_BASE

The configuration described here assumes the web application is deployed using a WAR file installed in a JETTY_BASE directory, not the default JETTY_HOME

```
minsky-base/
    etc/
        realm.properties  **
        test-realm.xml  **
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
        myapp.ini  **
    webapps/
        minskyOne-0.2.war
        minskyOne-0.2.xml
```