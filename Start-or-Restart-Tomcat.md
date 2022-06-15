If the DRC is not responding or there is a performance issue, restarting Tomcat may fix it.  Tomcat automatically restarts every weekday at 5:00 a.m.

1. [Log into the DRC production or test server](Terminal access to the production or test server).
1. `sudo service tomcat restart`

You will see something similar to the following:

```
Redirecting to /bin/systemctl restart tomcat.service
```
