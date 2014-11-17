If the DRC is not responding or is slow and restarting Tomcat does not fix the problem, it's possible the DRC is being hit with a denial of service attack.  This will only happen with the production DRC server since the test DRC server is not accessible off campus.

Use the steps below to view the current connections to the DRC

1. Log into the productions DRC server:<br />`ssh libdspprod.private`

1. Run the netstat command to see all of the server's connections.  Filter the results to only show connections to the DRC servers's port 80 (192.168.244.248:80):<br />` netstat -plant | grep '192.168.244.248:80'`

1. If you see
