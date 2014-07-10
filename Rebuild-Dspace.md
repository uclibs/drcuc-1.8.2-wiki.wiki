1. [Log into the DRC production or test server](Terminal access to the production or test server).
1. `sudo su - dspace`
1. `cd /usr/local/src/dspace/drcuc-1.8.2/dspace`
1. Make the needed changes (if any) to the source code
1. `mvn clean package`
1. `cd /usr/local/src/dspace/drcuc-1.8.2/dspace/target/dspace-1.8.2-build`
1. `ant update`