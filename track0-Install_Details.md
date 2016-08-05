These are the steps required to set up a track0 install.


***
**_IMPORTANT NOTE!_ These instructions are currently in _DRAFT_ form.  These may change significantly until they are stabilized.  _Track0 will never be meant for production use!_**
***


## Table of Contents
* Install QubesOS
* Create stock CentOS HVM.
  * This will cloned to start all other CentOS-based HVMs.
  * Install CentOS 7 (1511) Minimum
  * Install updates
  * Install additional recommended software by this project
* Clone stock CentOS HVM to new ProxyVM
  * Set up ModSecurity
  * Set up mod_proxy
* Clone stock CentOS HVM to new IPAServerVM
  * Set up FreeIPA
* Clone stock CentOS HVM to new TestProjectTargetVM
* Configure networking
