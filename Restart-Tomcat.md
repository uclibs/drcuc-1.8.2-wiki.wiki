If the DRC is not responding or there is a performance issue, restarting Tomcat may fix it.  Tomcat automatically restarts every weekday at 5:00 a.m.

1. [Log into the DRC production or test server](Terminal access to the DRC production or test server).
1. `sudo su - dspace`
1. `sudo service tomcat restart`

You will see something similar to the following:

```
Starting tomcat: Using CATALINA_BASE:   /local/tomcat      [  OK  ]
Using CATALINA_HOME:   /local/tomcat
Using CATALINA_TMPDIR: /local/tomcat/temp
Using JRE_HOME:        /usr
Using CLASSPATH:       /local/tomcat/bin/bootstrap.jar:/local/tomcat/bin/tomcat-juli.jar
Using CATALINA_PID:    /local/tomcat/logs/catalina.pid
```
