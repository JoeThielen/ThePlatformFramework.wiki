These are the steps required to set up a track0 install.


***
**_IMPORTANT NOTE!_ These instructions are currently in _DRAFT_ form.  These may change significantly until they are stabilized.  _Track0 will never be meant for production use!_**
***

<a name="#toc"/>
## Table of Contents (TOC)
* [Server hardware selection](#hardware)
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

<a name="#hardware"/>
## Server hardware selection
This install requires a dedicated hardware computer. You can not use a VM, since the primary system OS is a VM hypervisor itself.

Since there will be more than a few VMs running on this machine, it should be as fast a system as you can get, with as much memory as you can pack into it.

* CPU
  * In order to use the hardware VM features, you'll need to get a CPU with:
    * [Intel VT-x or AMD-V](https://en.wikipedia.org/wiki/X86_virtualization#Intel_virtualization_.28VT-x.29) 
    * [Intel VT-d/IOMMU](https://en.wikipedia.org/wiki/X86_virtualization#Intel-VT-d)
    * **It may be necessary to enable these settings in the system BIOS / setup before they can be used by the OS!**
  * For Intel, this means a Core i5 or Core i7.
  * For AMD, this means (**_??? - need information here_**)
  * Additionally, due to multiple VMs running simultaneously, **it's recommend *at least* to use a quad-core CPU.**
* RAM

* [Return to TOC](#toc)