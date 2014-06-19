Older logs in `/local/tomcat/logs` should be tared and compressed monthly to save space.

Example: 

1. `sudo su - dspace`
1. `cd /local/tomcat/logs`
1. `tar -czf localhost_access_log.2014-04.tar.gz localhost_access_log.2014-04-*`
1. `rm localhost_access_log.2014-04-*`

The example above will combine all of the access logs from April 2014 into a single compressed file.