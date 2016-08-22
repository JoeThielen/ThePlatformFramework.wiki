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
* [Create TPF Keycloak Server VM](#tpfkc)
  * Clone stock CentOS HVM to new TPF Keycloak Server VM
  * Configure networking / hostname / hosts
  * Set up Keycloak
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
