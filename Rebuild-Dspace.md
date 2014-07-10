1. [Log into the DRC production or test server](Terminal access to the production or test server).
1. `sudo su - dspace`
1. `cd /usr/local/src/dspace/drcuc-1.8.2/dspace`
1. Make the needed changes (if any) to the source code
1. `mvn clean package`
    * If there are download failures...
        1. `wget --no-check-certificate https://raw.githubusercontent.com/escline/InstallCert/master/InstallCert.java`
        1. `javac InstallCert.java`
        1. `java InstallCert m2.duraspace.org:443`
        1. `mvn -Djavax.net.ssl.trustStore=jssecacerts clean package`
1. `cd /usr/local/src/dspace/drcuc-1.8.2/dspace/target/dspace-1.8.2-build`
1. `ant update`
    * Instead of a full update, you can do a partial update
        1. `ant update_code`
        1. `ant update_webapps`
1. Commit the source code changes to Git