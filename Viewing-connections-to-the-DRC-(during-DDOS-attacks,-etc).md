If the DRC is not responding or is slow and [restarting Tomcat](https://github.uc.edu/uclibs/drcuc-1.8.2/wiki/Start-or-Restart-Tomcat) does not fix the problem, it's possible the DRC is being hit with a denial of service attack.  This will only happen with the production DRC server since the test DRC server is not accessible off campus.

Use the steps below to view the current connections to the DRC:

1. Log into the production DRC server:<br />`ssh libdspprod.private`

1. View the current dspace log in /usr/local/dspace/log to see if there are lots of entries with _maximum number of sessions exceeded_.  If so, the DRC server is likely being overloaded.  Proceed to the next step.<br />`tail -n 200 /usr/local/dspace/log/dspace.log.2014-11-16` (replace the date with current day)

1. Run the **netstat** command to see all of the server's connections.  Filter the results to only show connections to the DRC server's port 80 (192.168.244.248:80):<br />` netstat -plant | grep '192.168.244.248:80'`

1. In the output you see, the column of IP addresses on the right represents connections to the DRC.  If you see dozens of connections from the same **external** IP address(es), those machines may be involved in an attack that is overloading the DRC server.
```
tcp        0      0 ::ffff:192.168.244.248:80   ::ffff:96.28.7.9:47970
tcp        0      0 ::ffff:192.168.244.248:80   ::ffff:131.123.21.115:7224
tcp        0      0 ::ffff:192.168.244.248:80   ::ffff:10.24.1.11:30183
tcp        0      0 ::ffff:192.168.244.248:80   ::ffff:157.55.39.89:29336
tcp        0      0 ::ffff:192.168.244.248:80   ::ffff:131.123.21.115:61315
```  
Run the netstat command several times to see if the IP addresses are changing or remain the same.  If you see some addresses over and over, UCit may be able to block those addresses from the DRC.

