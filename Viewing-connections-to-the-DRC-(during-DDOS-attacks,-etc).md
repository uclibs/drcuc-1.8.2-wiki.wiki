If the DRC is not responding or is slow and [restarting Tomcat](https://github.uc.edu/uclibs/drcuc-1.8.2/wiki/Start-or-Restart-Tomcat) does not fix the problem, it's possible the DRC is being hit with a denial of service attack.  This will only happen with the production DRC server since the test DRC server is not accessible off campus.

Use the steps below to view the current connections to the DRC:

1. Log into the productions DRC server:<br />`ssh libdspprod.private`

1. Run the netstat command to see all of the server's connections.  Filter the results to only show connections to the DRC servers's port 80 (192.168.244.248:80):<br />` netstat -plant | grep '192.168.244.248:80'`

1. In the output you see, the column of IP addresses on the right represents connections to the DRC.  If you see very many connections from the same IP address(es), those machines may be involved in an attack that is overloading the DRC server.  

Run the netstat command several times to see if the IP addresses are changing or remain the same.  If they remain the same, UCit may be able to block those addresses from the DRC.

