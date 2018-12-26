# Properties

Properties are accessed like this -
``` Java
ServletContext sc = req.getServletContext();
String v = sc.getInitParameter("my.property.name");
```
## Setting properties

Properties can be set within the WAR file, in ```web.xml``` or in the Jetty deployable descriptor file.  The deployable descriptor file is an XML file with the same name as the WAR file but with ```.xml``` extension rather than ```.war```. This file is placed in the ```webapps``` directory with the WAR file.   

## Naming properties