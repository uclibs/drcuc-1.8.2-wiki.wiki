If the DRC is not responding or there is a performance issue, restarting Tomcat may fix it.  Tomcat automatically restarts every weekday at 5:00 a.m.

1. [Log into the DRC production or test server](Terminal access to the production or test server).
1. `sudo su - dspace`
1. `sudo /etc/init.d/httpd restart`

You will see the following:
```
Stopping httpd:                                            [  OK  ]
Starting httpd:                                            [  OK  ]
```