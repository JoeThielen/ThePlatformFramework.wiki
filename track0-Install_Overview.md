This is only an overview/outline of the steps required to set up a track0 install.  Too see the fully detailed prcedure, refer to the [track0-Install_Details](track0-Install_Details) wiki article.

***
**_IMPORTANT NOTE!_ These instructions are currently in _DRAFT_ form.  These may change significantly until they are stabilized.  _Track0 will never be meant for production use!_**
***

This install requires a dedicated hardware computer.  You can not use a VM, since the primary system OS is a VM hypervisor itself.

* Before starting...
  * Timezone considerations
* Server hardware selection
* Install QubesOS
  * Updating Qubes
* Create TPF Firewall VM
  * Set up SSH port forwarding from outside world
* Create TPF Work VM
* Create stock CentOS HVM.
  * *This will cloned to start all other CentOS-based HVMs.*
  * Install CentOS 7 (1511) Minimum
  * Install updates
  * Install additional recommended software by this project
* Create TPF Proxy VM
  * Clone stock CentOS HVM to new TPF Proxy VM
  * Configure networking / hostname / hosts
  * Set up _ModSecurity_
  * Set up _mod_proxy_
* Create TPF IPA Server VM
  * Clone stock CentOS HVM to new TPF IPA Server VM
  * Configure networking / hostname / hosts
  * Set up _FreeIPA_
* Create TPF Test Project VM
  * Clone stock CentOS HVM to new Test Project VM
  * Configure networking / hostname / hosts
* Configure networking / port forwarding

