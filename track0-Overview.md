.

.
# **_track0 is now inactive and archived, no further progress will be made on track0!_**
.

.


track0 is currently planned to make use of the following components:

* [QubesOS](https://www.qubes-os.org/) is the system OS.
* [CentOS 7](https://www.centos.org/) will be the HVM OS for the HVMs on QubesOS.
* HVMs (*Hardware VMs*)
  * Proxy VM - CentOS HVM set up as a reverse proxy.
    * Loaded with:
      * [ModSecurity](https://www.modsecurity.org/)
      * [mod_proxy](http://httpd.apache.org/docs/current/mod/mod_proxy.html) 
  * FreeIPA Server VM - CentOS HVM providing *auth* and *Identity Management (IdM)* functionality.
    * Loaded with:
      * [FreeIPA](https://www.freeipa.org)

* A diagram showing the *track0* platform components:
  * ![A diagram showing the platform components.](https://github.com/JoeThielen/ThePlatformFramework/raw/master/Platform-With_Your_Project.png)
