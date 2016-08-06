This page lists some helpful Qubes commands.  This is simply for reference.

* Create a new firewall VM (from dom0):
  * `qvm-create VMNAME --proxy --label COLOR`
* Link a VM to a Net VM (from dom0):
  * `qvm-prefs -s VMNAME netvm NETVMNAME`
* Set a VM to automatically boot on startup:
  * `qvm-prefs -s VMNAME autostart true`
* Show information about VMs (from dom0):
  * Show preferences/settings:
    * `qvm-prefs -l VMNAME`
  * Show basic info:
    * `qvm-ls VMNAME`
  * Show network info (IPs):
    * `qvm-ls -n VMNAME`
* Run a command in another VM:
  * These can be done from dom0. 
  * These can also be done from other VMs, but there are security considerations.
    * If this is run from another VM, it may return **Request refused**.
  * Basic usage:
    * `qvm-run VMNAME COMMAND`
  * Show output:
    * `qvm-run -p VMNAME COMMAND`
