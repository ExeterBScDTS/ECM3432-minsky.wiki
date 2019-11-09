## Building warfiles

### pom.xml

```xml
    <groupId>minskyOne</groupId>
    <artifactId>minskyOne</artifactId>
    <version>0.1</version>
    <packaging>war</packaging>
```

### jetty-web.xml

```xml
<Configure>
    <Set name="contextPath">/minskyOne-0.1</Set>
    <Set name="war"><SystemProperty name="jetty.home" default="."/>/</Set>
</Configure>
```

### Other files

The application name, as it appears in the webapp url, is used by SimpleWebappTest.war 

## Properties

Properties are accessed like this -
``` Java
ServletContext sc = req.getServletContext();
String v = sc.getInitParameter("my.property.name");
```
## Setting properties

Properties can be set within the WAR file, in ```web.xml``` or in the Jetty deployable descriptor file.  The deployable descriptor file is an XML file with the same name as the WAR file but with ```.xml``` extension rather than ```.war```. This file is placed in the ```webapps``` directory with the WAR file.   

## Naming properties

The precedence of properties set in different files is not always obvious.  For this reason I have adopted a naming convention where values set in the installation environment have names such as ```minsky.camera.path``` and any default value set in ```web.xml``` is named ```minsky.camera.path.default```. This means both properties are visible to the application, but the internal logic will favour the one without ```.default```.

## Paths and files

https://docs.oracle.com/javase/10/docs/api/java/nio/file/Paths.html

For absolute paths use ```java.nio.file.Paths.get()``` e.g.
``` Java
String file = "/etc/passwd";
List<String> lines = Collections.emptyList();  
lines = Files.readAllLines(Paths.get(filePath), StandardCharsets.UTF_8)
```
For paths relative to the webapp home, i.e. files bundled within the webapp, use ```ServletContext``` e.g.
``` Java
ServletContext cntx= req.getServletContext();
String filename = cntx.getRealPath("images/test.png");
File file = new File(filename);
FileInputStream in = new FileInputStream(file);
```
## Authentication

<https://www.eclipse.org/jetty/documentation/current/configuring-security.html>

<https://www.eclipse.org/jetty/javadoc/9.4.22.v20191022/org/eclipse/jetty/security/JDBCLoginService.html>