These are the detailed steps required to set up a track0 install.


***
⚠ **_IMPORTANT NOTE!_ These instructions are currently in _DRAFT_ form.  These may change significantly until they are stabilized.  _Track1 will never be meant for production use!_**
***

***
⚠ **_IMPORTANT NOTE!_ Some portions of this document mirror those of _track0_.  Therefore, many sections may refer straight to the same sections of the _track0_ install details.**
***




<a name="toc"/>
## Table of Contents (TOC)
* [Before starting...](#beforestarting)
* [Server hardware selection](#hardware)
* [Install QubesOS](#qubesinstall)
* [Create TPF Firewall VM](#tpffirewall)
* [Create TPF Work VM](#tpfwork)
* [Create stock CentOS HVM](#stockcentos)
* [Create TPF Proxy VM](#tpfproxy)
* [Create TPF Keycloak VM](#tpfkc)
  * [Clone stock CentOS HVM to new TPF Keycloak VM](#tpfkc_clone)
  * [Configure networking / hostname / hosts](#tpfkc_net)
  * [Set up Keycloak](#tpfkc_kc)
* Create TPF Test Project VM
* Configure networking / port forwarding

<a name="beforestarting"/>
## Before starting...
Installing *TPF* is not a simple process.  There are many, many steps.  And they must be done mostly in order.  Therefore it may be advisable to print out the following two documents:
* [Track1-Install Overview](track0-Install_Overview) - This can be used to *check off* items as you accomplish them.  Also for taking notes.
* 📝 [Track1-Settings Cheat Sheet](track1-settings_cheat_sheet) - This can be used to write down important information about your install.  **_PLEASE CONSIDER PRINTING THIS BEFORE STARTING IF YOU ARE NEW TO Qubes!_**
  * Passwords - There are more than a few!
  * IP addresses - There are more than a few of these too!

[Return to TOC](#toc)

<a name="beforestarting_tz"/>
### Timezone considerations
Before starting this project you should think about what timezone you wish to use.  It's recommended for uniformity that you use [https://en.wikipedia.org/wiki/Coordinated_Universal_Time](*UTC (Universal Coordinated Time)*), especially if your project is going to be used by people from outside of your local area.  In the USA, too often, we tend to think very locally within our own timezone and not realize others live in different timezones, as well the fact that when dealing with computers and data it's good to have and use a standard.  So, if you're project is only ever going to be used by one organization / business and all it's employees are local, it may be fine to choose your local timezone.  However, it's recommended, especially for a new project starting from scratch, to use *UTC* for all internal functions, then when displaying or reporting a date to transform that into whatever the current users local/preferred timezone is.

* Find the name and offset for your timezone from the [Wikipedia list of timezones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).
  * Note the values in the *TZ* and *UTC offset* fiends (not *UTC DST offset*).
    * If you're going to use UTC, the TZ value is *Etc/UTC* and the offset is *+00:00*
  * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), write these down for the **_TPF-TZ_** and **_TPF-TZ-OFFSET_** setting values.


<a name="hardware"/>
## Server hardware selection

** Please refer to this same section in the [track0 - Install Details](track0-Install_Details#hardware) document.**

[Return to TOC](#toc)

<a name="qubesinstall"/>
## Install QubesOS

** Please refer to this same section in the [track0 - Install Details](track0-Install_Details#qubesinstall) document.**

[Return to TOC](#toc)


<a name="tpffirewall"/>
## Create TPF Firewall VM

** Please refer to this same section in the [track0 - Install Details](track0-Install_Details#tpffirewall) document.**

[Return to TOC](#toc)


<a name="tpfwork"/>
## Create TPF Work VM

** Please refer to this same section in the [track0 - Install Details](track0-Install_Details#tpfwork) document.**

[Return to TOC](#toc)


<a name="stockcentos"/>
## Create stock CentOS HVM

** Please refer to this same section in the [track0 - Install Details](track0-Install_Details#stockcentos) document.**

[Return to TOC](#toc)


<a name="tpfproxy"/>
## Create TPF Proxy VM

** Please refer to this same section in the [track0 - Install Details](track0-Install_Details#tpfproxy) document.**

[Return to TOC](#toc)


<a name="tpfkc"/>
## Create TPF Keycloak VM

📌⛔⚠ **_IMPORTANT NOTE!_ This entire section, and all sub-sections (for _TPF Keycloak VM_), are not yet complete!**

[Return to TOC](#toc)


<a name="tpfkc_clone"/>
### Clone stock CentOS HVM to new TPF Keycloak VM

📌⛔⚠ **_IMPORTANT NOTE!_ This entire section, and all sub-sections (for _TPF Keycloak VM_), are not yet complete!**

* From a terminal in *Dom0*:
  * Clone the new HVM named *tpf-keycloak* from *tpf-stock_centos_7*
    * `qvm-clone tpf-stock_centos_7 tpf-keycloak`
  * Set the HVM's firewall to *tpf-firewall* and set the HVM label.
    * `qvm-prefs -s tpf-keycloak netvm tpf-firewall`
    * `qvm-prefs -s tpf-keycloak label gray`
  * Set the HVM to automatically start when Qubes boots up
    * `qvm-prefs -s tpf-keycloak autostart true`
  * Get the IP address for the new VM:
    * `qvm-ls -n tpf-keycloak`
    * The IP address is in the *ip* column
      * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), write this down for the **_TPF-KCVM-IP_** setting value.
  * Start the HVM manually (unless you are going to reboot)
    * `qvm-start tpf-keycloak`

[Return to TOC](#toc)


<a name="tpfkc_net"/>
### Configure networking / hostname / hosts

📌⛔⚠ **_IMPORTANT NOTE!_ This entire section, and all sub-sections (for _TPF Keycloak VM_), are not yet complete!**

* From within the HVM, log in as the *root* user and perform the following operations.
  * Change the user passwords
    * Because we just cloned the *stock CentOS 7 HVM*, The *root* and *tpf* user passwords are the same.
      * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), these are the values for the **_TPF-STOCKVM-ROOTPASS_** and **_TPF-STOCKVM-TPFPASS_** settings.
    * Change these passwords:
      * `passwd root`
        * ⛔⚠ **_IMPORTANT NOTE!_ DO NOT USE THE SAME PASSWORDS!  Each and every VM password should be unique.  Use established best practices here.**
        * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), write this down for the **_TPF-KCVM-ROOTPASS_** setting value.
      * `passwd tpf`
        * ⛔⚠ **_IMPORTANT NOTE!_ DO NOT USE THE SAME PASSWORDS!  Each and every VM password should be unique.  Use established best practices here.**
        * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), write this down for the **_TPF-KCVM-TPFPASS_** setting value.
  * Change the hostname
    * Run the `nmtui` command.  Choose the option to *Set system hostname*.
      * Set the hostname to *keycloak.theplatformframework.com*
  * Change the IP address
    * Run the `nmtui` command again.  Choose the option to *Edit a connection*. 
      * Choose the connection *eth0* and then *Edit...*.
      * Change the IP address to the address we found above.  
        * In *IPv4 CONFIGURATION* in *Addresses*
          * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), use the value for the **_TPF-KCVM-IP_** setting.
          * ⚠ *Ensure to append `/32` to the end of the IP Address!*
            * ⛔ NOT `/24`, otherwise Qubes networking will have issues!
        * The other information should remain the same.
  * Update the */etc/hosts* file
    * Edit the */etc/hosts* file
      * Change the line for *stock.theplatformframework.com*
        * Change the hostname from *stock* to *keycloak* (should be done twice on that line, for each instance of the hostname *stock*).
        * Change the IP address to what we just set up.
* Now reboot the keycloak HVM.  
  * ⚠ Qubes doesn't actually allow VMs to be automatically rebooted, so just shut it down, then you'll have to start it again manually.

[Return to TOC](#toc)


<a name="tpfkc_kc"/>
### Set up Keycloak

📌⛔⚠ **_IMPORTANT NOTE!_ This entire section, and all sub-sections (for _TPF Keycloak VM_), are not yet complete!**

[Return to TOC](#toc)