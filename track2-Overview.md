track2 is currently planned to make use of the following components:

* [QubesOS](https://www.qubes-os.org/) is the system OS.
* [CentOS 7](https://www.centos.org/) will be the HVM OS for the HVMs on QubesOS.
* HVMs (*Hardware VMs*)
  * Proxy VM - CentOS HVM set up as a reverse proxy.
    * Loaded with:
      * [ModSecurity](https://www.modsecurity.org/)
      * [mod_proxy](http://httpd.apache.org/docs/current/mod/mod_proxy.html) 
  * Keycloak VM - CentOS HVM providing *auth* and *Identity Management (IdM)* functionality.
    * Loaded with:
      * [Keycloak](http://www.keycloak.org)
  * DB VM - CentOS HVM providing database/graph functionality.
    * This VM will be hidden behind the primary project VM for enhanced security / compartmentalization.
    * Loaded with:
      * [MySQL](http://www.mysql.org) - **_OPTIONAL!_** - For traditional RDBMS needs.
      * [Neo4j](http://www.neo4j.com) - **_OPTIONAL!_** - For graphing needs.
  * eSig VM - HVM providing digital signature / encryption capabilities for files and information.
    * **_NOTE!_**  This is currently **_tentative_**, the exactly details will be worked out during *track2* development!
  * TPF Administration VM - CentOS HVM providing the following administrative services:
    * **_NOTE!_** The below services are currently **_tentative_**, not all may actually materialize during *track2* development
      * SSH access from the outside world.
      * Centralized backups
      * Centralized logs ?
      * Monitoring / Alerting of internal TPF HVMs
        * Possibly using [Nagios](http://www.nagios.org)
        * Monitor HVM status:
          * Uptime
          * Disk Space
          * etc...
      * Possibly also communicate with QubesOS Dom0 via a back-channel for the purposes of ensuring VMs are running and/or making changes.