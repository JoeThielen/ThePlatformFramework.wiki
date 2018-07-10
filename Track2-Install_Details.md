---

---

# *IMPORTANT NOTE!!!* - THIS PROJECT IS NOT CURRENTLY UNDER ACTIVE DEVELOPMENT!

---

---

These are part **1** of **3** of the detailed steps required to set up a track2 install.


***
⚠ **_IMPORTANT NOTE!_ These instructions are currently in _DRAFT_ form.  These may change significantly until they are stabilized.**
***

**Legend:**
* The ⛔ symbol indicates a very important warning, something you must not ignore.
* The ⚠ symbol indicates an important note or warning, something you should pay attention to. 
* The 📝 symbol indicates a reference to a setting in the [Track2-Settings Cheat Sheet](track2-settings_cheat_sheet).
* The ⟳ symbol indicates a full Qubes machine reboot is required. 
* The 📌 symbol indicates information in this page which will likely be updated in the future.
* The ✹ symbol indicates a *personal preference*, information which may be safely ignored.


<a name="toc"/></a>
## Table of Contents (TOC)
* [Before starting...](#beforestarting)
  * [Timezone considerations](#beforestarting_tz)
* [Server hardware selection](#hardware)
* [Install QubesOS](#qubesinstall)
  * [Qubes 3.2 Initial Setup](#qubesinstall_32)
  * [Post-Qubes Install](#qubesinstall_postinstall)
  * [Updating Qubes](#qubesinstall_updating)
  * [Determine Network Info](#qubesnetworkinfo)
* [Create TPF Firewall VM](#tpffirewall)
* [Create TPF Work VM](#tpfwork)
  * [Enable VM automatic shutdown on system shutdown](#tpfwork_autoshutdown)
* [Create TPF Certificate Authority VM](#tpfca)
  * [Clone Qubes fedora-23 VM to new TPF Certificate Authority VM](#tpfca_clone)
  * [Set up Organization *root* Certificate Authority](#tpfca_orgsetup)
  * [Set up *TPF*-specific *intermediate* Certficate Authority](#tpfca_tpfsetup)
  * [Set up *TPF* Server Cert Certficate Authority](#tpfca_tpfsrvsetup)
  * [Copy important certificates to *tpf-work*](#tpfca_copycerts)
  * [Enable VM automatic shutdown on system shutdown](#tpfca_autoshutdown)
* [Create stock CentOS HVM](#stockcentos)
  * [Obtain CentOS 7 Minimal ISO and put on work VM.](#stockcentos_obtain)
  * [Create a blank Qubes HVM](#stockcentos_createhvm)
  * [Install CentOS 7 Minimal on blank HVM](#stockcentos_installonhvm)
  * [Fix an issue with Qubes and CentOS HVMs](#stockcentos_fixqubesissue)
  * [Install updates](#stockcentos_updates)
  * [Install additional recommended software by this project](#stockcentos_addlsw)
  * [Further setup](#stockcentos_furthersetup)
  * [Wrapping up](#stockcentos_wrappingup)
  * [Enable networking between tpf-stock_centos_7 and tpf-work](#stockcentos_worknet)
* [Create TPF Proxy VM](#tpfproxy)
  * [Clone stock CentOS HVM to new TPF Proxy VM](#tpfproxy_clone)
  * [Configure networking / hostname / hosts](#tpfproxy_net)
  * [Enable networking between tpf-proxy and tpf-work](#tpfproxy_worknet)
  * [Set up ModSecurity](#tpfproxy_modsec)
  * [Set up mod_proxy](#tpfproxy_modproxy)
  * [Enable VM autostart on boot and crash](#tpfproxy_autostart)
* [Create TPF Keycloak VM](#tpfkc)
  * [Clone stock CentOS HVM to new TPF Keycloak VM](#tpfkc_clone)
  * [Configure networking / hostname / hosts](#tpfkc_net)
  * [Enable networking between *tpf-keycloak* and *tpf-work* and *tpf-proxy*](#tpfkc_worknet)
  * [Create SSL/TLS certificate for this server](#tpfkc_ssl)
  * [Set up Keycloak](#tpfkc_kc)
  * [Enable VM autostart on boot and crash](#tpfkc_autostart)
  * [Set up proxy VM for access to Keycloak](#tpfkc_proxy)
* [Create TPF Primary Project VM](#tpfprimary)
  * [Clone stock CentOS HVM to new Primary VM](#tpfprimary_clone)
  * [Configure networking / hostname / hosts](#tpfprimary_net)
  * [Enable networking between *tpf-primary*, *tpf-work*, *tpf-proxy*, and *tpf-keycloak*](#tpfprimary_worknet)
  * [Enable VM autostart on boot and crash](#tpfprimary_autostart)



<a name="beforestarting"/></a>
## Before starting...
Installing *TPF* is not a simple process.  There are many, many steps.  And they must be done mostly in order.  Therefore it may be advisable to print out the following two documents:
* [Track2-Install Overview](track2-Install_Overview) - This can be used to *check off* items as you accomplish them.  Also for taking notes.
* 📝 [Track2-Settings Cheat Sheet](track2-settings_cheat_sheet) - This can be used to write down important information about your install.  **_PLEASE PRINT THIS BEFORE STARTING!_**
  * Passwords - There are more than a few!
  * IP addresses - There are more than a few of these too!
  * Other various settings - There are more than a *more than a* few of these.

[Return to TOC](#toc)

<a name="beforestarting_tz"/></a>
### Timezone considerations
Before starting this project you should think about what timezone you wish to use.  It's recommended for uniformity that you use [*UTC (Universal Coordinated Time)*](https://en.wikipedia.org/wiki/Coordinated_Universal_Time), especially if your project is going to be used by people from outside of your local area.  In the USA, too often, we tend to think very locally within our own timezone and not realize others live in different timezones, as well the fact that when dealing with computers and data it's good to have and use a standard.  So, if you're project is only ever going to be used by one organization / business and all it's employees are local, it may be fine to choose your local timezone.  However, it's recommended, especially for a new project starting from scratch, to use *UTC* for all internal functions, then when displaying or reporting a date to transform that into whatever the current users local/preferred timezone is.

* Find the name and offset for your timezone from the [Wikipedia list of timezones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).
  * Note the values in the *TZ* and *UTC offset* fiends (not *UTC DST offset*).
    * If you're going to use UTC, the TZ value is *Etc/UTC* and the offset is *+00:00*
  * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write these down for the **_TPF-TZ_** and **_TPF-TZ-OFFSET_** setting values.


<a name="hardware" /></a>
## Server hardware selection
This install requires a dedicated hardware computer. You can not use a VM, since the primary system OS is a VM hypervisor itself.

Since there will be more than a few VMs running on this machine, it should be as fast a system as you can get, with as much memory as you can pack into it.

* Qubes Compatibility
  * Because the system will be based around the Qubes OS, it's extremely important to try and ensure the hardware you select is known to be compatible with it.  The Qubes project maintains it's own *Hardware Compatibility List (HCL)* which is a great reference.
    * [Qubes System Requirements](https://www.qubes-os.org/doc/system-requirements/)
    * [Qubes Hardware Compatibility List](https://www.qubes-os.org/hcl/)
  * It is very helpful to the Qubes project and other Qubes users to know about working (and non-working) hardware configurations!  **This will also benefit other *The Platform Framework* users.**
    * [Qubes: How do I Submit a Report to the Hardware Compatibility List?](https://www.qubes-os.org/doc/hcl/#generating-and-submitting-new-reports)
* CPU
  * In order to use the hardware VM features, you'll need to get a CPU with:
    * [Intel VT-x or AMD-V](https://en.wikipedia.org/wiki/X86_virtualization#Intel_virtualization_.28VT-x.29) 
    * [Intel VT-d/IOMMU](https://en.wikipedia.org/wiki/X86_virtualization#Intel-VT-d)
    * **It may be necessary to enable these settings in the system BIOS / setup before they can be used by the OS!**
  * For Intel, this means a Core i5 or Core i7.
  * For AMD, this means 📌 **_??? - need information here_**
  * Additionally, due to multiple VMs running simultaneously, **it's recommend *at least* to use a quad-core CPU.**
* RAM
  * The more memory the better.  **It's recommended *at least* to use 16GB of RAM**
* Storage
  * 📌 **_??? - need information here_**
* Networking
  * 📌 **_??? - need information here_**
  * Multiple networking adapters may enable the complete separation of TPF network traffic within qubes.  i.e., creating a totally separate *net VM*.  [See Track2-Ideas and Questions wiki page for more information](track2-Ideas_and_Questions#multiple-network-adapters)

[Return to TOC](#toc)

<a name="qubesinstall"/></a>
## Install QubesOS

* First, of course, you must download a copy of Qubes.  The downloads and instructions are here: https://www.qubes-os.org/downloads/
  * These instructions were created for Qubes version 3.2.  They may very well work for future 3.x versions as well.  However, it is likely the next version will be 4.0 and may be radically different.
* ⚠ **_IMPORTANT NOTE!_**  If the target machine has *Intel VT-x/AMD-V* or *Intel VT-d/IOMMU* you may need to turn these on in the computers *BIOS*.  The instructions for doing so are beyond the scope of this document.  
  * ⛔ **If you do not do this, you will be losing out on important functionality related to security!!!**  
     * i.e., it may be possible for VMs to break into each other and/or the base hypervisor.  This is not advisable in any way shape or form.
* After putting Qubes on a USB drive (or DVD), boot the target machine with the Qubes media.
* On the first screen choose *Install Qubes R3.x*.
  * Alternatively, you may of course also choose *Test media and install Qubes R3.x* option.
* Choose your language.
* On the *INSTALLATION SUMMARY* screen:
  * Click on *TIME & DATE*
    * Choose your timezone as discussed above in the [Timezone considerations](#beforestarting_tz) section.
      * If selecting *UTC*, select *Etc* in *Region*, then *Coordinated Universal Time* in *City*.
    * Click the *Done* button in the upper-left hand corner.
  * Click on *SOFTWARE SELECTION*
    * On the right-hand side, under *Add-Ons for Selected Environment*, uncheck *ALL* items.
      * Including *Debian 8* and *Whonix*.  
        * We will not be using these.
    * Click the *Done* button in the upper-left hand corner.
  * Click on *INSTALLATION DESTINATION* under *SYSTEM*.  
    * Choose which disk(s) you wish to install Qubes to by clicking on them (if they are not selected already).
       * If a given disk has been marked correctly, it will have a checkmark on it.
    * Uncheck the *Encrypt my data.* checkbox on the left near the bottom!
        * ⚠ **_IMPORTANT NOTE!_** If you leave this box checked, then your system will not be able to boot by itself, without someone entering a password.  So if there is a storm or the power is interrupted for any reason and the machine reboots, it will just sit there awaiting a human being to enter the password!
    * Click the *DONE* button.
    * On the *INSTALLATION OPTIONS* pop-up window:
      * ⚠ If there are existing partitions, then you should click the *Reclaim space* button in the lower-right hand corner. 
         * ⚠ You should not leave existing data on this new server.  You should be installing Qubes from scratch and let it take over the whole system.
         * On the *RECLAIM DISK SPACE* screen, click on the *Delete all* button on the right-hand side near the bottom.
           * Then click the *Reclaim space* button in the lower-right hand corner.
      * Click the *Continue* button.
* Back on the *INSTALLATION SUMMARY* screen click on the *Begin Installation* button in the lower-right hand corner.
* ⚠ On the *CONFIGURATION* screen you **DO NOT** need to click on *ROOT PASSWORD*.
  * ⛔ **DO NOT SET A ROOT PASSWORD**
* Click on *USER CREATION*
  * Create a user named *tpfadmin*
  * Uncheck the *Require a password to use this account* option.
    * ⛔ **DO NOT** create a password for this user!
  * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write down **_tpfadmin_** for the **_QUBES-USERNAME_** setting value and **_NONE_** for the **_QUBES-USERPASS_** setting value.
  * Click the *Done* button in the upper-left hand corner.
* *Wait until installation has completed...*
* When it has competed click the *Reboot* button in the lower-right hand corner.
  * ⚠ You may need to remove the Qubes installation media, or set your device boot order to the correct boot drive in BIOS.

[Return to TOC](#toc)


<a name="qubesinstall_32"/></a>
### Qubes 3.2 Initial Setup

⚠ **This is Qubes 3.2 Specific!**

* After reboot you will arrive at the *INITIAL SETUP* screen.
* Click on *QUBES OS* under *SYSTEM*.
  * Ensure the *Create default system qubes* checkbox is checked.
  * *Uncheck* the *Create default application qubes* checkbox.
    * ⚠ **NOTE:** If you are not familiar with Qubes and/or you're only exploring *TPF* right now, you may leave this checkbox checked if you wish.  It will simply create some extra VMs that we aren't going to use for *TPF*, but you may find them helpful in learning Qubes.  However, when setting up Qubes for production *TPF* use, it is advised to *NOT* have these VMs.
  * Click the *Done* button in the upper-left hand corner.
  * *Wait until configuration has completed...*
* Back on the *INITIAL SETUP* screen, click the *FINISH CONFIGURATION* button in the lower-right hand corner.

[Return to TOC](#toc)


<a name="qubesinstall_postinstall"/></a>
### Post-Qubes Install

* You will now be asked to log in.  The username should already be pre-populated with the *tpfadmin* user.
  * ⚠  We did not create a password, so just click the *Log In* button.
* After logging in you should now be at the Qubes graphical user interface.
  * ⚠ On the *Welcome to the first start of the panel* dialog, click the *Use default config* button.
  * The *Qubes VM Manager* window should be open which shows *ALL* VMs & HVMs.  
    * Click the last icon on the right... it looks like a circle which is half green.  This will show ALL VMs, regardless of if they're active or not.
    * Click *View* then Check the box for *IP*.
      * This is helpful, as it will give you the Qubes IP address of each Qube/VM/HVM.
    * There should only be four VMs listed at this point (unless you let Qubes create the other VMs above):
      * *dom0* is the user interface VM.  i.e., what you're using now.
      * *sys-net* is the VM which handles network traffic and is the *ONLY* VM which will have direct contact with the physical network interface.
      * *sys-firewall* is the firewall VM.  We will actually be copying this and creating our own firewall VM specifically for *TPF*.  This will be explained later.
      * *fedora-23* is also called a *template VM* because it can be used as a template for other VMs.
* The first thing we need to do is set Qubes up to automatically log in as the *tpfadmin* user.
  * **_NOTE:_** Helpful information taken from: https://groups.google.com/forum/#!topic/qubes-users/CTSzbNHSgBU
  * If we do not do this then the server will not be able to boot by itself, i.e., after a power outage.
  * Click on the *Application Launcher Menu*
    * This is in the upper-left hand corner of the screen.  This is a small square icon with a *Q* in it.  Click on *Terminal Emulator*.
  * ⚠ This is the *dom0* terminal.  This is where all major Qubes configuration is done.  
    * You may need to become the superuser to do certain tasks.
      * To do so, issue this command:

          ```sh
          sudo su
          ```

    * ✹ **_PERSONAL PREFERENCE_** If you are a vi/vim user:
        * You may wish to add the following to both /etc/virc and /etc/vimrc
            * `colorscheme evening`
        * If you always want to use vim instead of vi, add this to /etc/bashrc
            * `alias vi=vim`
        *  ⚠ **NOTE:** These settings might not have an effect until after you reboot.

    * Edit the */etc/lightdm/lightdm.conf* file.
      * Find these lines and uncomment them.

          ```
          pam-service=lightdm
          pam-autologin-service=lightdm-autologin
          ```

      * Then find these lines and uncomment them.  Also, ensure to add `tpfadmin` to the `autologin-user= ` line as noted below.

          ```
          autologin-user=tpfadmin
          autologin-user-timeout=0 
          ```

  * ⟳ Now reboot the machine to ensure what we've done works.
    * To do so:
      * Click on the *Application Launcher Menu*.
      * Click on the *Log Out* option at the bottom of the menu.
      * Uncheck the *Save session for future logins* checkbox.
      * Click on Restart.
      * The server will now reboot.
      * When finished you should be brought back to the Qubes GUI without having to log in!
        * ⛔ If you are asked to log in again, you must go back and ensure the */etc/lightdm/lightdm.conf* file has been edited correctly!  **DO NOT PROCEED UNTIL THIS HAS BEEN SUCCESSFULLY COMPLETED!!!**
* Now we need to set up a static IP address.  This machine will be a server with other users interacting with it from outside the machine.  We will also be setting up firewall rules later which require a static IP.
  * To configure a static IP:
    * Right-click on the on the networking icon in the system tray
    * Click *Edit Connections*.
    * Click on your active network connection. 
      * i.e., *Ethernet - Wired connection 1*
    * Click the *Edit* button to the right.
      * Click on *IPv4 Settings*.
      * In the *Method* drop-down select *Manual*.
      * In the *Addresses* section click *Add*.
        * Add the IP address, netmask (typically *255.255.255.0*) and gateway.
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write down the IP address for the **_QUBES-EXTIP_** setting value.
      * Add one or more DNS servers in *DNS servers*.
        * Usually you can use the gateway IP address, or, if failing that, use Google's free DNS service at the following IP addresses:
          * 8.8.8.8 (*Primary*)
          * 8.8.4.4 (*Secondary*)
      * Click the *Save* button.
    * Click the *Close* button.
  * ⟳ Reboot!

[Return to TOC](#toc)


<a name="qubesinstall_updating"/></a>
### Updating Qubes

* ⛔⚠ **DO NOT SKIP THIS PROCESS!** It is *extremely* important to keep your system up to date!
* **_NOTE:_** Helpful information taken from: [Updating Software in dom0](https://www.qubes-os.org/doc/software-update-dom0/)
  * Additional helpful Qubes documentation: [Common Tasks](https://www.qubes-os.org/doc/)
* Update *dom0*
  * Start a *dom0* terminal. 
    * Issue this command:

        ```sh
        sudo qubes-dom0-update -y
        ```

      * *This may take a while!*
      * If you are asked *Is this ok*, type `y` and press ENTER.
    * Because we've updated a major portion of the system we will now need to reboot and make sure everything still functions correctly.
      * ⟳ Reboot!
* Update the *Fedora Template*
  * In the *Qubes VM Manager* window, find the *fedora-23* VM.  
    * If you do not see it, click the last icon on the right... it looks like a circle which is half green.  This will show ALL VMs, regardless of if they're active or not.
    * Right-click on the *fedora-23* VM and select *Update VM*.
      * ⚠ If *Update VM* is grayed out and not available, first try *Start/Resume VM*... after a bit the *Update VM* option should become available.
      * ⚠ You may be asked if you want to start the VM.  Click *Yes*.
      * A new window should pop up which runs the package update manager.
      * If you are asked *Is this ok*, type `y` and press ENTER.
      * *This may take a while!*
        * ⚠ _This may take a **VERY** long while!_
    * Because we've updated a major portion of the system we will now need to reboot and make sure everything still functions correctly.
    * ⟳ Reboot!

[Return to TOC](#toc)


<a name="qubesnetworkinfo"/></a>
### Determine Network Info 

Before you get too far along, it will be helpful to know the following network-related info.

* Open up a terminal in the sys-net VM
  * To open up a terminal in the *sys-net* VM (or *sys-firewall* VM)...
    * Click on the *Application Launcher Menu*.
    * Click on *ServiceVM: sys-net*
    * Click on *sys-net: Terminal*
  * Run this command to get a list of network interfaces and their IP addresses...
    * `sudo ifconfig | grep -i cast`
  * Find the interface which has the machines IP address and note it's name.  
    * This is the one with the static IP you set up during Qubes setup.
    * This is the outermost IP which gets you out of the machine and onto your physical network.
    * Example: Interface name: **enp0s1** - IP address: **10.0.1.104**
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write down the interface name for the **_QUBES-SYSNET-IFNAME_** setting value.

[Return to TOC](#toc)

<a name="tpffirewall"/></a>
## Create TPF Firewall VM
After installing and updating Qubes, we're going to create a new firewall VM which is specific to *TPF*.

But wait, doesn't Qubes already come with a firewall VM (*sys-firewall*)?  Yes, it sure does.  However, _especially during **track2** research and development_, it's likely that you will wish to explore Qubes and it's functionality.  Since Qubes can automatically come with other VMs (*work, personal, vault, etc...*), we want to separate and compartment/isolate them from *TPF*.  

* Open a terminal in Dom0
* Create the firewall VM as a proxy VM:
  * `qvm-create tpf-firewall --proxy --label gray`
* Then link our new firewall VM to the system net VM.
  * `qvm-prefs -s tpf-firewall netvm sys-net`
* Set the firewall to automatically start when Qubes boots up
  * `qvm-prefs -s tpf-firewall autostart true`
* Get the IP address for the firewall VM:
  * `qvm-ls -n tpf-firewall`
    * The firewall IP address is in the *ip* column
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-FIREWALLVM-IP_** setting value.
    * The IP address in the *ip_back* column is the one which all other TPF VMs will use as a gateway
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-NETWORK-GW_** setting value.
* Start the VM
  * In the *Qubes VM Manager* right-click on *tpf-firewall* and click *Start/Resume VM*
    * Alternatively you can issue the following command in a *dom* terminal:

        ```sh
        qvm-start tpf-firewall
        ```

[Return to TOC](#toc)


<a name="tpfwork"/></a>
## Create TPF Work VM

**NOTE**: This step is not strictly necessary.  This step is also not recommended if you are setting up a production environment.  However, especially during *track2* creating a *work* VM for use strictly within the TPF environment can aid you when doing development.  It can provide you with a method to use Firefox and other programs.

* Clone the system *fedora-23 VM* and set netvm to *tpf-firewall*
  * From *dom0* console:

      ```sh
      qvm-clone fedora-23 tpf-work
      ```

    * This will take a few moments to complete as it is copying files.

      ```sh
      qvm-prefs -s tpf-work netvm tpf-firewall
      qvm-prefs -s tpf-work label gray
      ```

    * Get the IP address for the new VM:

      ```sh
      qvm-ls -n tpf-work
      ```

      * The IP address is in the *ip* column
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-WORKVM-IP_** setting value.
    * Allow network/Internet access:

      ```sh
      qvm-firewall tpf-work --policy=allow --icmp=allow --dns=allow
      ```

    * Start the VM

      ```sh
      qvm-start tpf-work
      ```

* Create a shortcut to a browser in the *tpf-work* VM.
  * Click the *Application Launcher Menu*
  * Click on *Template: tpf-work*. 
  * Click on *tpf-work: Add more shortcuts...*.
  * From the items in the *Available* box click on *Firefox* then click the `>` button.
  * Click the *OK* button.
  * ⚠ **NOTE:** You can now access the *Firefox* web browser within the *TPF* network by:
    * Click the *Application Launcher Menu*
    * Click on *Template: tpf-work*. 
    * Click on *tpf-work: Firefox*
* Enable X11 forwarding for the SSH client on *tpf-work*.
  * Start a terminal in the *tpf-work* VM.
  * Edit the */etc/ssh/ssh_config* file.
  * Find this line:

      ```
      #   ForwardX11 no
      ```

  * Change it to:

      ```
      ForwardX11 yes
      ```

* ⚠ **_IMPORTANT NOTE!_** At this point you can now pull up the same instructions you are reading via the *Firefox* web browser in the *tpf-work* VM.  **THIS IS EXTREMELY HELPFUL!**  This means you can now copy and paste things, rather than typing them in manually.  This can save you a LOT of time, and also save you from creating errors during transcription!
    * Please read the following Qubes document about how to copy and paste within Qubes... it is very much worth your time, as it will save you a lot of time in the future!
        * [Qubes - Copy and Paste](https://www.qubes-os.org/doc/copy-paste/)
    * Additionally, while copying and pasting to/from the *Dom0* is restricted even further, it IS possible.
        * [Copying from, and to, Dom0](https://www.qubes-os.org/doc/copy-from-dom0/)
        * **_IMPORTANT NOTE_**:  Using this method will save you a LOT of time in the very next section, where we are creating systemd scripts in dom0.  These scripts are not by any means short nor quick to type!  And one single error could render them useless, causing you many hours of pain and frustration during debugging!!!  Just copy and paste the file contents into a file in the */home/user* directory of the *tpf-work* VM, then using the following example to copy that file!
        * For example, to copy a file from the */home/user* directory of *tpf-work* to the */tmp/* directory of *Dom0*, you can issue this command in *Dom0*:
            * `qvm-run --pass-io tpf-work 'cat /home/user/FILENAME' > /tmp/FILENAME`
        * **_IMPORTANT NOTE_**:  Unfortunately, this method does not work for the *CentOS* VMs we've created, it only works with Qubes VM's that we've cloned... i.e., *tpf-work*.

[Return to TOC](#toc)


<a name="tpfwork_autoshutdown"/></a>
### Enable VM automatic shutdown on system shutdown

Qubes has an issue if certain VMs/HVMs are left running during system shutdown.  Therefore, we need a custom way to have it automatically shutdown properly.  We can achieve this via *systemd*.  

* In a terminal in *dom0*:
  * Create a file named `/usr/lib/systemd/user/tpf-work-hvm-shutdown.service` with the following contents:

      ```
      [Unit]
      # This script ensures that the HVM will be stopped at user logout/shutdown, 
      # otherwise the system will hang on shutdown/reboot.
      Description=Stop the tpf-work VM on user logout/system shutdown.
      Before=systemd-exit.service

      [Service]
      # This is a oneshot type of service, as we need it to pay attention to our
      # "Before" requirement in the above "Unit" section.  A simple type of service
      # will not do so.
      Type=oneshot
      # We need a dummy program to run at startup, as we're only actually focused on 
      # shutdown.
      ExecStart=/bin/true
      # In order for the service to "stay running" we need to set "RemainAfterExit".
      RemainAfterExit=yes
      # This is what actually shuts down the HVM.
      ExecStop=/bin/sudo /bin/qvm-shutdown tpf-work --force --wait

      [Install]
      WantedBy=default.target
      ```

  * Then enable these service using this command:
    * ⛔⚠ **_IMPORTANT NOTE!_**  These commands should be executed in the *dom0* terminal when **NOT** in **sudo** nor **su** mode (*i.e., not as root or a user with elevated privileges*)!  This is because the second command needs to run as the *tpfadmin* user itself.

      ```sh
      systemctl --user enable tpf-work-hvm-shutdown
      systemctl --user start tpf-work-hvm-shutdown
      ```

[Return to TOC](#toc)


<a name="stockcentos"/></a>
## Create stock CentOS HVM

<a name="stockcentos_obtain"/></a>
### Obtain CentOS 7 Minimal ISO and put on *work VM*.

* Direct method (via wget)
  * Start terminal from the *tpf-work* VM
    * Start Menu -> Template: tpf-work -> tpf-work: Terminal
    * Issue these commands:
      * `cd ~/Downloads`
      * `wget http://buildlogs.centos.org/rolling/7/isos/x86_64/CentOS-7-x86_64-Minimal.iso`
    * Verify the SHA256 checksum/hash (from the [CentOS 7 ISOs checksum page](http://buildlogs.centos.org/rolling/7/isos/x86_64/sha256sum.txt.asc):

        ```sh
        wget http://buildlogs.centos.org/rolling/7/isos/x86_64/sha256sum.txt.asc
        grep `sha256sum ./CentOS-7-x86_64-Minimal.iso` sha256sum.txt.asc
        ```

        * This should return at least one line.  
          * ⛔⚠ **_IMPORTANT NOTE!_** If nothing is returned, then it did not match and you MUST NOT CONTINUE!  You need to try the download again and ensure you get a good match.
* Manual method
  * Start Firefox from the *tpf-work* VM
    * Start Menu -> Template: tpf-work -> tpf-work: Firefox
  * Use this link to get the *rolling update* Minimal ISO.  This contains the latest updates, which will save you time and effort when it comes time to initially update it!
    * [CentOS 7 Rolling Update Minimal ISO](http://buildlogs.centos.org/rolling/7/isos/x86_64/CentOS-7-x86_64-Minimal.iso)
  * Alternatively: [CentOS download page](https://www.centos.org/download/)

[Return to TOC](#toc)

<a name="stockcentos_createhvm"/></a>
### Create a blank Qubes HVM
* From a terminal in *Dom0*:
  * Create the new HVM named *tpf-stock_centos_7*
    * `qvm-create tpf-stock_centos_7 --hvm --label gray`
  * Link the new HVM to Net VM *tpf-firewall* 
    * `qvm-prefs -s tpf-stock_centos_7 netvm tpf-firewall`
  * Allow the HVM to have access to 1GB of RAM.  
    * Your *CentOS* will thank you for this.
   
      ```sh
      qvm-prefs -s tpf-stock_centos_7 memory 1024
      ```

  * Get the IP addresses assigned to this HVM (*assigned by Qubes regardless of if OS is loaded yet*)
    * `qvm-ls -n tpf-stock_centos_7`
      * The IP is in the *ip* column
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-STOCKVM-IP_** setting value.
      * The gateway (and DNS IP) in the *gateway/DNS* column should match the value we wrote down for **_TPF-NETWORK-GW_**

[Return to TOC](#toc)

<a name="stockcentos_installonhvm"/></a>
### Install CentOS 7 Minimal on blank HVM
* Start the HVM using the CentOS 7 ISO as a virtual CDROM drive (from *dom0* terminal):
  * `qvm-start tpf-stock_centos_7 --cdrom=tpf-work:/home/user/Downloads/CentOS-7-x86_64-Minimal.iso`
* By default, the first screen for CentOS 7 asks you if you wish to test the media.  Since we already did a sha256 checksum/hash it's not likely there is an issue.  Of course, you can choose to do this if you wish.  
  * Choose *Install CentOS 7*
  * *Screenshot 01*
* Choose your language
  * *Screenshot 02*
* You should now see the *INSTALLATION SUMMARY* screen.  
  * *Screenshot 03*
  * Depending upon your screen resolution, there may be a vertical scroll bar leading to additional items (especially *NETWORK & HOST NAME*)
    * *Screenshot 04*
* Configure Networking
  * Click on *NETWORK & HOSTNAME*, near the bottom of the *INSTALLATION SUMMARY* screen.  
  * *Screenshot 05*
  * Enter the hostname *stock.tpf.local* in the *Host name:* field in the bottom-left hand corner of the screen and hit the *Apply* button.
    * *Screenshot 06*
  * Click the *Configure* button in the lower-right hand corner of the screen.
    * Click the *General* tab near the top.
      * Check the checkbox which reads *Automatically connect to this network when it is available*
      * *Screenshot 07*
    * Click the *IPv4 Settings* tab near the top.
      *Screenshot 08*
      * From the *Method* drop-down, select the *Manual* option.
      * Click the *Add* button to the right of the *Addresses* section.
        * Enter the IP address assigned by Qubes.
          * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is **_TPF-STOCKVM-IP_** setting value.
        * Enter the *Netmask* value of *255.255.255.255*
          * ⛔ DO NOT USE **_255.255.255.0_**!
        * Enter the Gateway value, which is from the TPF Firewall VM
          * _Not the external IP from the firewall, but the **ip_back** value_
            * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is **_TPF-NETWORK-GW_** setting value.
      * In the *DNS servers:* field, enter the same IP we just entered for *Gateway*.
          * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is **_TPF-NETWORK-GW_** setting value.
      * *Screenshot 09*
      * Click the *Save* button.
  * The network interface should now show as *ON* and *Connected*, using the details we just set up.
    * ⚠ **Note:** If it does not show as *ON* nor *Connected*, then click the *OFF* to turn it *ON*.
    * *Screenshot 10*
  * Click the *Done* button in the upper-left hand corner of the screen.
* Configure Date/Time
  * Click on *DATE & TIME*, near the top of the *INSTALLATION SUMMARY* screen.
    * *Screenshot 11*
    * Ensure the *Network Time* in the upper-right hand corner of the screen is set to *ON*. 
      * If it is not, you can NOT change it manually, there is something wrong with the networking setup, you must go back and fix the networking, then come back to this step! 
      * ⛔ **DO NOT SKIP THIS STEP!  ENSURING COORDINATED TIME BETWEEN ALL VMs IS EXTREMELY IMPORTANT AND MAY CAUSE SERIOUS PROBLEMS AND HEADACHES DOWN THE ROAD IF IGNORED HERE!**
    * Choose the timezone you selected at the start of the project.
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is **_TPF-TZ_** setting value.
  * Click the *Done* button in the upper-left hand corner of the screen.
* Configure storage
  * Click on *INSTALLATION DESTINATION*, near the bottom of the *INSTALLATION SUMMARY* screen.
    * *Screenshot 12*
    * In the *Local Standard Disks* section there should be two drives.
      * The first one should be something like *20GiB* in size.
      * The second one will be much smaller, something like *2048 MiB* (2GiB).
    * Click on the *20 GiB* drive.  
      * After doing so a checkmark should appear on it.
    * *Other Storage Options* section, check the *I will configure partitioning* option.
    * *Screenshot 13*
    * Click the *Done* button in the upper-left hand corner of the screen.
    * You will now see a screen for *MANUAL PARTITIONING*
      * *Screenshot 14*
    * In the section labeled *New CentOS 7 Installation*:
    * In the middle there is a drop-down that usually defaults to *LVM*.  
      * Change this, select *Standard Partition* from the drop-down list.
    * Click the link for *Click here to create them automatically*
    * It should now have created three entries:
      * */boot*
      * */*
      * *swap*
    * *Screenshot 15*
    * Click the *Done* button in the upper-left hand corner of the screen.
    * A window labeled *SUMMARY OF CHANGES* will pop up.  Click the *Accept Changes* button.
* At this point we should be ready to continue with the installation.  Click the *Begin Installation* in the bottom-right hand corner of the screen.
  * *Screenshot 16*
  * Now we need to set up two users.
  * First we need to set up the *root* admin user.
    * Click on *ROOT PASSWORD*
      * *Screenshot 17*
      * Enter a password for the root user.
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-STOCKVM-ROOTPASS_** setting value.
      * Click the *Done* button in the upper-left hand corner of the screen.
    * Click on *USER CREATION*
      * ⛔ **DO NOT SKIP THIS STEP** - We will be disabling network root access to our HVMs!
        * Therefore we will require a secondary user.
      * *Screenshot 18*
      * Enter *tpf* in the *Full Name* field.
      * Enter a password for this user.
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-STOCKVM-USERPASS_** setting value.
      * Click the *Done* button in the upper-left hand corner of the screen.
* NOW WE WAIT - Until CentOS 7 is finished installing.
* When it's finished press the *Reboot* button in the lower-right hand corner of the screen.
  * *Screenshot 19*
  * ⚠ **NOTE:**  Qubes will not actually allow the HVM to reboot, it will just shutdown and disappear.  **This is OK, we don't want it started just yet...**

[Return to TOC](#toc)

<a name="stockcentos_fixqubesissue"/></a>
### Fix an issue with Qubes and CentOS HVMs
* There is an issue with Qubes and CentOS HVMs which may prevent the CentOS HVM from booting every time.
  * [Issue documentation on GitHub](https://github.com/QubesOS/qubes-issues/issues/1943)
* The temporary fix is to edit the */usr/share/qubes/vm-template-hvm.xml* file (in a *Dom0* terminal after becoming *root*) and do the following:
  * Near the bottom, change this line:
    * `<input type='tablet' bus='usb'/>`
  * To
    * `<input type='mouse' bus='ps2' />`
* ⚠ **NOTE:** This file is reported to get replaced on a Qubes update.  
  * 📌 Issue to be followed up [here](https://github.com/JoeThielen/ThePlatformFramework/wiki/track2-Ideas_and_Questions#questions)

[Return to TOC](#toc)

<a name="stockcentos_updates"/></a>
### Install updates
* Start the *tpf-stock_centos_7* HVM
  * This can be done either from a terminal in *dom0* **OR**, more easily, from the *Qubes VM Manager* in the Qubes GUI.
    * Via terminal:
      * `qvm-start tpf-stock_centos_7`
    * Via *Qubes VM Manager*:
      * Open the *Qubes VM Manager*
      * Right-click on the entry for *tpf-stock_centos_7* 
      * Click *Start/Resume VM*
* ⛔⚠ **_IMPORTANT NOTE!_** - If CentOS does not start after 2 minutes, try this:
  * Kill the VM (in the *Qubes VM Manager* right-click on it and choose *Kill VM*).
  * Start it again.
  * Immediately when the GRUB boot screen comes up hit *e*.  This will allow you to edit the boot entry.
  * Find the line with *rhgb* in it (you may have to scroll down by hitting the down arrow on your keyboard).
    * Remove this text from that line:
      * `rhgb`
    * Add this text to that line:
      * `modprobe.blacklist=bochs_drm consoleblank=0 acpi=off apm=off`
  * Then hit *CTRL-X* and it will attempt to boot again.
    * If this workaround works, then *be sure* to follow the instructions in the *Fix an issue with framebuffer driver causing VM delay during boot...* section of [Further setup](#stockcentos_furthersetup) below!!!
  
* Log in as the *root* user using the password you set up during the stock CentOS 7 install.
  * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this would be the **_TPF-STOCKVM-ROOTPASS_** setting value.
* Verify networking works

    ```sh
   ping -c 4 www.google.com
    ```

    * ⛔ **IF NETWORKING IS NOT WORKING, YOU MUST RESOLVE THIS ISSUE BEFORE CONTINUING!**
* Install a utility which will decrease the amount of stuff we need to download (*deltarpm*)
  * Doing a system update can mean downloading *A LOT* of stuff.  This utility will help decrease that amount.

    ```sh
    yum install -y deltarpm
    ```

* Do a system update

    ```sh
    yum update -y
    ```


    * *This may take awhile*
* Add the [*Extra Packages for Enterprise Linux (or EPEL)*](https://fedoraproject.org/wiki/EPEL) software repository.  This gives us access to certain additional packages not available in the Fedora stock repo.

    ```sh
    yum install -y epel-release
    ```

[Return to TOC](#toc)


<a name="stockcentos_addlsw"/></a>
### Install additional recommended software by this project
* Install additional packages which provide additional possibly helpful functionality
  * ⚠ **NOTE:**  It may not be 100% necessary to install all of these packages.  This is just a list of extra packages which the project author has found helpful from time to time.  **_It is assumed in all TPF instructions that these packages will be installed.  If you choose not to install these packages, you may need to do so manually at some point in the future if functionality is missing!_**

    ```sh
    yum install -y nmap lynx xorg-x11-xauth vim-enhanced bzip2 smartmontools policycoreutils-python zip unzip rsync lftp gvim htop cabextract ntfs-3g ntfsprogs  setroubleshoot-server sshpass net-tools wget bc ctags jq pv pinentry-gtk git
    ```

* **If you have any other software you personally use, you may install it here.**  However, please take the following considerations into mind:
  * ⛔ **DO NOT INSTALL Apache, mod_ssl, any database (MySQL, MariaDB, etc...)** - Doing so will cause problems when we clone this stock VM for other purposes!
  * ⚠ **Consider the security ramifications of the particular software you are installing!**
  * Examples of things you would add here:
    * Text editors!  *vim & gvim* are installed via the commands above.

[Return to TOC](#toc)

<a name="stockcentos_furthersetup"/></a>
### Further setup
* **FIREWALLD** - The minimal version of CentOS does not install firewalld by default!
  * `yum -y install firewalld`
  * `systemctl start firewalld`
  * `systemctl enable firewalld`
* SSH
  * Turn off *root* user access
    * Edit /etc/ssh/sshd_config
    * Find this line:
      * `#PermitRootLogin yes`
    * Change it to:
      * `PermitRootLogin no`
  * Start & enable SSHD
    * `systemctl restart sshd`
    * `systemctl enable sshd`
  * Open SSH port in firewall
    * `firewall-cmd --add-service ssh`
    * `firewall-cmd --add-service ssh --permanent`
* Disable other unnecessary services
  * `systemctl stop postfix`
  * `systemctl disable postfix`
* Install & enable [sysstat - Performance monitoring tools for Linux](https://github.com/sysstat/sysstat)
  * `yum install -y sysstat`
  * `systemctl start sysstat`
  * `systemctl enable sysstat`
* Enable *rc.local* functionality
  * `chmod +x /etc/rc.d/rc.local`
* Set the system to update it's *update cache* (*YUM repo*) data every night.

  ```sh
  echo "  07 03 *  *  * root yum clean all" >> /etc/crontab
  echo "  17 03 *  *  * root yum makecache fast --randomwait=120" >> /etc/crontab
  ```

* Edit */etc/hosts*
  * Edit the */etc/hosts* file
    * Add a line like this:
      * `10.137.3.9  stock.tpf.local stock`
        * ⚠ NOTE!  There are *TWO* spaces between `10.137.3.9` and `stock.tpf.local`
        * ⚠ NOTE!  `stock` is repeated twice.  First is for the *Fully Qualified Domain Name* and second is for just the hostname itself.
        * Where `10.137.3.9` Is the IP address for this HVM as assigned by Qubes.
          * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is **_TPF-STOCKVM-IP_** setting value.
        * This command may work:

            ```sh
            sudo echo `ifconfig | grep -A 1 eth0 | tail -1 | tr -s " " | cut -d" " -f3`"  "`hostname`" "`hostname | cut -d"." -f1` >> /etc/hosts
            ```
* Fix an issue with framebuffer driver causing VM delay during boot...
  * The following is a fix to remove a VM delay during boot, causing a message like `BUG: soft lockup - CPU#0 stuck for 23s! [systemd-udevd:244]` to occur.  
  * Edit the file */etc/default/grub*
    * Find the line which starts:
      * `GRUB_CMDLINE_LINUX=`
    * Remove this text from that line:
      * `rhgb`
    * Add this text to that line:
      * `modprobe.blacklist=bochs_drm consoleblank=0 acpi=off apm=off`
  * Run this command:
    
      ```sh
      grub2-mkconfig --output=/boot/grub2/grub.cfg
      ```

[Return to TOC](#toc)

<a name="stockcentos_wrappingup"/></a>
### Wrapping up
* Finally, perform the following actions to ensure we have a good solid stock HVM:
  * Shutdown the *tpf-stock_centos_7* HVM
  * Start the *tpf-stock_centos_7* HVM
  * Ensure networking is functional


      ```sh
      ping -c 4 www.google.com
      ```

[Return to TOC](#toc)


<a name="stockcentos_worknet"/></a>
### Enable networking between *tpf-stock_centos_7* and *tpf-work*.

By default, VMs/HVMs in Qubes are not allowed to talk to each other.  They can only speak to their *net VM*.  In our case this is *tpf-firewall*.  So we need to add rules in *tpf-firewall* to allow them to speak to each other.  This is quite helpful, as it enables you to do things like SSH from the *tpf-work* VM to an HVM like *tpf-stock_centos_7*.  It also enables you to run commands on the HVM which may require an X / GUI.  We don't install an X server / GUI in our *TPF* HVMs.

* Start a new terminal in *tpf-firewall*.
* Edit the file */rw/config/qubes-firewall-user-script*
  * Add the following rules:
    * Don't forget to replace the values for **TPF-WORKVM-IP** and **TPF-STOCKVM-IP** below!
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), these are the **_TPF-WORKVM-IP_** and **TPF-STOCKVM-IP** setting values.

        ```sh
        # Allow tpf-work and tpf-stock_centos_7 to talk to each other.
        iptables -I FORWARD 2 -s TPF-WORKVM-IP -d TPF-STOCKVM-IP -j ACCEPT
        iptables -I FORWARD 2 -s TPF-STOCKVM-IP -d TPF-WORKVM-IP -j ACCEPT
        ```

    * For example, if **TPF-WORKVM-IP** is `10.137.3.8` and **TPF-STOCKVM-IP** is `10.137.3.9` then the rules would look like:

        ```sh
        # Allow tpf-work and tpf-stock_centos_7 to talk to each other.
        iptables -I FORWARD 2 -s 10.137.3.8 -d 10.137.3.9 -j ACCEPT
        iptables -I FORWARD 2 -s 10.137.3.9 -d 10.137.3.8 -j ACCEPT
        ```

    * By default *qubes-firewall-user-script* will only run when VMs / HVMs change.  However, it also need to run on system startup.  Therefore we need to run *qubes-firewall-user-script* from *rc.local*.
      * Edit /rw/config/rc.local, this line:

        ```sh
        sudo /rw/config/qubes-firewall-user-script
        ```

* Ensure */rw/config/rc.local* and */rw/config/qubes-firewall-user-script* are executable.

    ```sh
    sudo chmod +x /rw/config/rc.local /rw/config/qubes-firewall-user-script
    ```

* Now run the */rw/config/qubes-firewall-user-script* script to enable the rules right now for the current session, as this file only runs on bootup.

    ```sh
    sudo /rw/config/qubes-firewall-user-script
    ```
* The *tpf-work* VM and *tpf-stock_centos_7* HVM should now to be able to talk to each other.
  * You can now start a terminal in *tpf-work* and SSH to *tpf-stock_centos_7* whenever you wish.
  * The network forwarding rules should also fix themselves automatically if either VM/HVM is restarted.
* Next we want to add a hostname entry in */etc/hosts* on *tpf-work* for *tpf-stock_centos_7*.
  * From a terminal in *tpf-work* edit the */etc/hosts* file.
    * Add a line like the following:
      * Don't forget to replace the value for **TPF-STOCKVM-IP** below!
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is the **_TPF-STOCKVM-IP** setting value.

        ```
        TPF-STOCKVM-IP  stock.tpf.local stock
        ```

  * Now you should be able to do this to SSH to the *tpf-stock_centos_7* HVM:

      ```sh
      ssh tpf@stock
      ```

[Return to TOC](#toc)


<a name="tpfca"/></a>
## Create TPF Certificate Authority VM

* ⛔⚠ **_IMPORTANT NOTE!_**  If you are an **expert** in the area of *Certificate Authorities*, and/or already maintain your own, then you may not necessarily need to create a TPF CA.  The various TPF VMs may benefit from having a central CA from which to issue SSL/TLS certs.  **If you are NOT an _expert_ in this area then complete this section!!!**

A [Certificate Authority](https://en.wikipedia.org/wiki/Certificate_authority) (_CA_) creates / signs SSL/TLS certificates, which are what web browsers (and other things) use to ensure communication is encrypted between two parties.  Since the aim of *TPF* is to be secure, then even communication within *TPF* and between the various *TPF* VMs should be encrypted/secured, and especially authenticated, as well.

Additionally these certificates can be used by individuals to sign documents!  This will be handled in another section in this *track*.  

In this section we'll be creating we will be creating three Certificate Authorities, in a *chain*:
* One is for your organization as a whole.  This will be the top-level CA, called your *root CA*.  This will be non-specific to *TPF*.  This can also be used for other purposes outside of *TPF* if you so wish!
  * **_IMPORTANT NOTE!_** If your organization already has its own CA, and you're able to get certs signed with it (i.e., you can figure out who to talk to and/or make it happen), then you can skip this CA.  **However, the following two are still necessary!**
* Next is for *TPF*-specific items.  This is below your *root* CA.  We will use this to create any other *TPF*-related CA.
* The final CA in this section will be for creating certificates for the various *TPF* VMs, so they can communicate with each other in an authenticated and/or encrypted manner.  This is below your *TPF* CA.
* In another section in this track we will (*optionally*) create a fourth CA, used for signing documents.

Typically, a CA, especially a high-level one, should be created and only used on a computer which has **NO** network access (neither Internet nor local nor _anything_).  This is a task well-suited for the Qubes OS, as Qubes VMs can be set up to have no network access!  This is what we're going to do for our CA.  The only way to transfer files to/from our CA will be via Qubes mechanisms which do not require the CA VM to have any type of networking.

Additionally, our CA will not be running full-time.  It will only be running when we need to use it. 

* ⛔⚠ **_IMPORTANT NOTE!_**  The *TPF CA* will require direct access to the *TPF* server!  This means monitor / keyboard / mouse!  If you plan on using your *TPF* server headlessly, this may be an issue, unless you have a method to manually connect these things when needed!!!

* ⛔⚠ **_IMPORTANT NOTE!_**  Please do not change the file names involved unless otherwise instructed.  For example, all key, certificate, and certificate request (CSR) files.  Unless you are an **expert**, leave them as stated, otherwise you may wind up lost.  When all CAs are completed there will be instructions on copying the files to be more aptly named for distribution!

[Return to TOC](#toc)


<a name="tpfca_clone"/></a>
### Clone Qubes fedora-23 VM to new TPF Certificate Authority VM

* Clone the system *fedora-23 VM* and **_TEMPORARILY_** set netvm to *tpf-firewall*

  * From *dom0* console:

      ```sh
      qvm-clone fedora-23 tpf-ca
      ```

  * Set the VM's firewall to *none* (*no networking*) and set the VM label.

      ```sh
      qvm-prefs -s tpf-ca netvm none
      qvm-prefs -s tpf-ca label green
      ```

  * Start the VM manually (unless you are going to reboot)

      ```sh
      qvm-start tpf-ca
      ```

[Return to TOC](#toc)


<a name="tpfca_orgsetup"/></a>
### Set up Organization *root* Certificate Authority

This first CA is for your organization as a whole.  You and/or this *TPF* installation may not be associated with an *organization*.  In that case, it still needs to be created, you will just consider this as the highest-level CA in the chain.

This CA will be used to sign the *TPF*-specific CA certs, including one for creating SSL/TLS certs for the *TPF* VMs, as well as an (*optional*) CA for use with creating certs for signing documents electronically/digitally.

* ⛔⚠ **_IMPORTANT NOTE!_**  If you or your organization already have a functional CA, and you are able to get certs signed by it, and you wish to use that one, then you may skip this section.  You can have the *TPF*-specific CA cert signed by your existing CA.

* Open a terminal in the *tpf-ca* VM and become the *root* user.

* Setup the directory structure and initialize some files.

  ```sh
  mkdir /root/ca-org-root
  chmod 700 /root/ca-org-root
  cd /root/ca-org-root
  mkdir certs crl csr newcerts private
  chmod 700 private
  touch index.txt
  echo 1000 > serial
  echo 1000 > crlnumber
  ```

* Next create a file named `/root/ca-org-root/ca-org-root.conf` and add the following contents:

  ```
  # OpenSSL root CA configuration file.                                           
  # Pieces of this were taken from the following links:                           
  # http://pki-tutorial.readthedocs.io/en/latest/expert/root-ca.conf.html         
  # https://jamielinux.com/docs/openssl-certificate-authority/_downloads/root-config.txt
                                                                                
  [ ca ]                                                                          
  # `man ca`                                                                      
  default_ca = CA_default                                                         
                                                                                
  [ CA_default ]                                                                  
  ca                = ca-org-root                                                 
  # Directory and file locations.                                                 
  dir               = .                                                           
  certs             = $dir/certs                                                  
  crl_dir           = $dir/crl                                                    
  new_certs_dir     = $dir/newcerts                                               
  database          = $dir/index.txt                                              
  serial            = $dir/serial                                                 
  RANDFILE          = $dir/private/.rand                                          
  name_opt          = multiline,-esc_msb,utf8 # Display UTF-8 characters          
                                                                                
  # The root key and root certificate.                                            
  private_key       = $dir/private/$ca.key.pem                                    
  certificate       = $dir/certs/$ca.cert.pem                                     
                                                                                
  # For certificate revocation lists.                                             
  crlnumber         = $dir/crlnumber                                              
  crl               = $dir/crl/$ca.crl.pem                                        
  crl_extensions    = crl_ext                                                     
  default_crl_days  = 30                                                          
                                                                                
  # SHA-1 is deprecated, so use SHA-2 instead.                                    
  default_md        = sha256                                                      
                                                                                
  cert_opt          = ca_default                                                  
  default_days      = 7300                                                        
  preserve          = no                                                          
  policy            = policy_strict                                               
                                                                                
  [ policy_strict ]                                                               
  # The root CA should only sign intermediate certificates that match.            
  # See the POLICY FORMAT section of `man ca`.                                    
  countryName             = match                                                 
  stateOrProvinceName     = match                                                 
  localityName            = match                                                 
  organizationName        = match                                                 
  organizationalUnitName  = optional
  commonName              = supplied
  emailAddress            = optional

  [ req ]
  # Options for the `req` tool (`man req`).
  default_bits        = 2048
  distinguished_name  = req_distinguished_name
  string_mask         = utf8only

  # SHA-1 is deprecated, so use SHA-2 instead.
  default_md          = sha256

  # Extension to add when the -x509 option is used.
  x509_extensions     = v3_ca

  [ req_distinguished_name ]
  # See <https://en.wikipedia.org/wiki/Certificate_signing_request>.
  countryName                     = Country Name (2 letter code)
  stateOrProvinceName             = State or Province Name
  localityName                    = Locality Name
  organizationName                = Organization Name
  organizationalUnitName          = Organizational Unit Name
  commonName                      = Common Name
  emailAddress                    = Email Address

  # Optionally, specify some defaults.
  countryName_default             = US
  stateOrProvinceName_default     =
  localityName_default            =
  organizationName_default        = (Your Full Organization Name Here)
  organizationalUnitName_default  = Root Certificate Authority
  commonName_default              = (Short/Abbr Organization Name Here) Root CA
  emailAddress_default            =

  [ v3_ca ]
  # Extensions for a typical CA (`man x509v3_config`).
  subjectKeyIdentifier = hash
  authorityKeyIdentifier = keyid:always,issuer
  basicConstraints = critical, CA:true
  keyUsage = critical, cRLSign, keyCertSign

  [ crl_ext ]
  # Extension for CRLs (`man x509v3_config`).
  authorityKeyIdentifier=keyid:always

  [ ocsp ]
  # Extension for OCSP signing certificates (`man ocsp`).
  basicConstraints = CA:FALSE
  subjectKeyIdentifier = hash
  authorityKeyIdentifier = keyid,issuer
  keyUsage = critical, digitalSignature
  extendedKeyUsage = critical, OCSPSigning
  ```

* Create *private* root CA key
  * This will ask for a new password.  This password is extremely important, as it's the password to your top-level CA.  You may only use this once - In the next step to create the *TPF* Intermediate CA.  However, you may need to use this at some point in the future - possibly the far future.  So keep all CA passwords somewhere safe!
    * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-CAVM-ORGROOTCAKEYPASS_** setting value.

  ```sh    
  openssl genrsa -aes256 -out private/ca-org-root.key.pem 4096
  ```

* After key creation we're fixing the file permissions.

  ```sh    
  chmod 400 private/ca-org-root.key.pem
  ```

* Next we will create the public *certificate*.
  * It will ask for the password we just created.
  * Nothing related to this CA is necessarily *TPF*-related!  This is more of a *top-level* CA, above *TPF* itself.   The next CA we create will be specifically for *TPF*.  That *TPF* CA will sit *below* this *top-level* CA.
  * This will also ask for location and organization info.  This is all specific to your organization, so fill it out appropriately.  For the organization name use the full and proper name of the organization.  If there is no organization involved you may fill in something else appropriate or meaningful, including your name if you wish.
    * ⛔⚠ **_IMPORTANT NOTE!_** The organization name and country must match **exactly** across **ALL** three CAs we will be creating!
  * For *Organizational Unit Name* you may simply use *Root Certificate Authority*.
  * For *Common Name* you may use a shortened version and/or abbreviation of the organization name then append it with the text *Root CA*.
  * Then enter the e-mail address of someone who would have knowledge of these CAs.  For an organization with more than one IT staff it would make sense to use a generic alias and not a persons direct e-mail, due to staff turnover.

  ```sh
  openssl req -config ca-org-root.conf -key private/ca-org-root.key.pem -new -x509 -sha256 -extensions v3_ca -out certs/ca-org-root.cert.pem
  ```

* Fix the file permissions
  * `chmod 444 certs/ca-org-root.cert.pem`


We now have a functional *top-level* organization Root CA.  You are free to use this CA for other purposes than just *TPF*!  This is why we've created this multi-level structure.  It is recommended that you do not use this CA for directly signing certificates, instead it should only be used to create subordinate / *intermediate* CAs (like we do with the following two).

[Return to TOC](#toc)


<a name="tpfca_tpfsetup"/></a>
### Set up *TPF*-specific *intermediate* Certficate Authority

This CA is below your organization CA, and is the overall CA for *TPF*-specific certificates.  This CA will only be used to facilitate the final two CAs (*TPF* Server CA and later on for digital signatures).

* Open a terminal in the *tpf-ca* VM and become the *root* user (*if you are not there already*).

* Setup the directory structure and initialize some files.

  ```sh
  mkdir /root/ca-tpf-intermediate
  chmod 700 /root/ca-tpf-intermediate
  cd /root/ca-tpf-intermediate
  mkdir certs crl csr newcerts private
  chmod 700 private
  touch index.txt
  echo 1000 > serial
  echo 1000 > crlnumber
  ```

* Next create a file named `/root/ca-tpf-intermediate/ca-tpf-intermediate.conf` and add the following contents:

  ```sh
  # OpenSSL intermediate CA configuration file.
  # Pieces of this were taken from the following links:
  # http://pki-tutorial.readthedocs.io/en/latest/expert/network-ca.conf.html
  # https://jamielinux.com/docs/openssl-certificate-authority/_downloads/root-config.txt

  [ ca ]
  # `man ca`
  default_ca = CA_default

  [ CA_default ]
  ca                = ca-tpf-intermediate
  # Directory and file locations.
  dir               = .
  certs             = $dir/certs
  crl_dir           = $dir/crl
  new_certs_dir     = $dir/newcerts
  database          = $dir/index.txt
  serial            = $dir/serial
  RANDFILE          = $dir/private/.rand
  name_opt          = multiline,-esc_msb,utf8 # Display UTF-8 characters

  # The root key and root certificate.
  private_key       = $dir/private/$ca.key.pem
  certificate       = $dir/certs/$ca.cert.pem

  # For certificate revocation lists.
  crlnumber         = $dir/crlnumber
  crl               = $dir/crl/$ca.crl.pem
  crl_extensions    = crl_ext
  default_crl_days  = 30

  # SHA-1 is deprecated, so use SHA-2 instead.
  default_md        = sha256
  
  cert_opt          = ca_default
  default_days      = 7300
  preserve          = no
  policy            = policy_strict

  [ policy_strict ]
  # The root CA should only sign intermediate certificates that match.
  # See the POLICY FORMAT section of `man ca`.
  countryName             = match
  stateOrProvinceName     = match
  localityName            = match
  organizationName        = match
  organizationalUnitName  = optional
  commonName              = supplied
  emailAddress            = optional

  [ req ]
  # Options for the `req` tool (`man req`).
  default_bits        = 2048
  distinguished_name  = req_distinguished_name
  string_mask         = utf8only

  # SHA-1 is deprecated, so use SHA-2 instead.
  default_md          = sha256

  # Extension to add when the -x509 option is used.
  x509_extensions     = v3_ca

  [ req_distinguished_name ]
  # See <https://en.wikipedia.org/wiki/Certificate_signing_request>.
  countryName                     = Country Name (2 letter code)
  stateOrProvinceName             = State or Province Name
  localityName                    = Locality Name
  organizationName                = Organization Name
  organizationalUnitName          = Organizational Unit Name
  commonName                      = Common Name
  emailAddress                    = Email Address

  # Optionally, specify some defaults.
  countryName_default             = US
  stateOrProvinceName_default     =
  localityName_default            =
  organizationName_default        = (Your Full Organization Name Here)
  organizationalUnitName_default  = (Project Short/Abbr Name Here) Intermediate Certificate Authority
  commonName_default              = (Short/Abbr Organization Name Here) (Project Short/Abbr Name Here) CA
  emailAddress_default            =

  [ v3_ca ]
  # Extensions for a typical CA (`man x509v3_config`).
  subjectKeyIdentifier = hash
  authorityKeyIdentifier = keyid:always,issuer
  basicConstraints = critical, CA:true
  keyUsage = critical, cRLSign, keyCertSign

  [ crl_ext ]
  # Extension for CRLs (`man x509v3_config`).
  authorityKeyIdentifier=keyid:always

  [ ocsp ]
  # Extension for OCSP signing certificates (`man ocsp`).
  basicConstraints = CA:FALSE
  subjectKeyIdentifier = hash
  authorityKeyIdentifier = keyid,issuer
  keyUsage = critical, digitalSignature
  extendedKeyUsage = critical, OCSPSigning
  ```

* Create *private* intermediate CA key
  * This will ask for a new password.  This password is also extremely important, as it's the password to your *TPF*-related CA.  This will likely only be used to create additional CAs.  However, you may need to use this at some point in the future - possibly the far future.  So keep all CA passwords somewhere safe!
    * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-CAVM-TPFCAKEYPASS_** setting value.

  ```sh    
  openssl genrsa -aes256 -out private/ca-tpf-intermediate.key.pem 4096
  ```

* After key creation we're fixing the file permissions.

  ```sh
  chmod 400 private/ca-tpf-intermediate.key.pem
  ```

* Next we will create the *certificate signing request* (*CSR*).
  * It will ask for the password we just created.
  * This CA *TPF*-specific.  This CA will reference the *TPF* name.  Therefore, if you are using *TPF* to build a branded system/product and you want to hide *TPF* related names, then, only when specifically instructed below, you may replace *TPF* with your project name, so your project and/or product name is displayed instead of *TPF*.
  * The country, state, locality, and organization name MUST match what was entered above for the *top-level* organization Root CA.  The idea here is that the top-level CA should only be used for creating *intermediate* CAs, and those CAs should match on that type of information, as they should all be from the same organization.
  * For *Organizational Unit Name* you should enter a short and/or abbreviated version of your project/brand name, followed by the text *Intermediate Certificate Authority*.  This identifies that the certificates signed and/or generated by this CA are not associated with the Root CA (but are subordinate to it) and are directly associated with the specific project.
  * For *Common Name* you should use the following three things, one after another (separated by a space):
    * A short and/or abbreviated version of your organization name (does NOT need to match the full one we just typed in).
    * A short and/or abbreviated version of your project/brand name.
    * The text "CA"
    * For example:
      * Short organization name: **NASA** (as opposed to what the acronym *NASA** stands for)
      * Short project/brand name: **ISS** (as opposed to what the acronym **ISS** stands for)
      * This would result in a *Common Name* of: *NASA ISS CA*.
  * Then enter the e-mail address of someone who would have knowledge of these CAs.  For an organization with more than one IT staff it would make sense to use a generic alias and not a persons direct e-mail, due to staff turnover.  This e-mail address may be more specific to the *TPF*-related project, if that is applicable.

  ```sh
  openssl req -config ca-tpf-intermediate.conf -new -sha256 -key private/ca-tpf-intermediate.key.pem -out csr/ca-tpf-intermediate.csr.pem
  ```

* Now we need to have our *top-level* organization Root CA sign the *CSR* we just created.
  * Copy the CSR to the org root CA CSR dir, then go there.

    ```sh
    cp csr/ca-tpf-intermediate.csr.pem /root/ca-org-root/csr
    cd /root/ca-org-root
    ```

  * Have the root CA sign the new intermediate CA CSR.
    * Here you will use the password for the *root CA*, **NOT** the *intermediate CA*!!!
    * `openssl ca -config ca-org-root.conf -extensions v3_ca -notext -in csr/ca-tpf-intermediate.csr.pem -out newcerts/ca-tpf-intermediate.cert.pem`

  * Now move new signed public cert back to the intermediate CA dir, go there, then fix the file permissions on the new certificate.

    ```sh
    mv newcerts/ca-tpf-intermediate.cert.pem /root/ca-tpf-intermediate/certs
    cd /root/ca-tpf-intermediate
    chmod 444 certs/ca-tpf-intermediate.cert.pem
    ```

* Create what is called a *PEM bundle* or *CA chain*.  This is a file which contains both the public *Intermediate* CA certificate as well as the public *Root* CA certificate.  This is useful in situations where you just want to distribute one file as opposed to two or more.  
  * Then fix the permission on the file.

    ```sh
    cat certs/ca-tpf-intermediate.cert.pem ../ca-org-root/certs/ca-org-root.cert.pem > certs/ca-tpf-intermediate-chain.cert.pem
    chmod 444 certs/ca-tpf-intermediate-chain.cert.pem
    ```

We now have a functional *intermediate* *TPF*-specific CA.  This CA is specifically for use with *TPF* and should not be used for anything not related to *TPF*.  Additionally, it is recommended that you do not use this CA for directly signing certificates, instead it should only be used to create further subordinate / *intermediate* CAs, one of which we will create in the next step.  Those *bottom-level* intermediate CAs should then be used to directly sign and/or create certificates.


[Return to TOC](#toc)


<a name="tpfca_tpfsrvsetup"/></a>
### Set up *TPF* Server Cert Certficate Authority

This CA will be used to sign certificates for individual *TPF* VMs.  i.e., for the various VMs which have web servers secured by HTTPS, the SSL/TLS certs used for that HTTPS will be signed by this CA.  Creating a centralized method to ensure each VM is who they say they are, and each VM knows who they are talking to, when using communications involving HTTPS.

* Open a terminal in the *tpf-ca* VM and become the *root* user (*if you are not there already*).

* Setup the directory structure and initialize some files.

  ```sh
  mkdir /root/ca-tpf-server
  chmod 700 /root/ca-tpf-server
  cd /root/ca-tpf-server
  mkdir certs crl csr newcerts private
  chmod 700 private
  touch index.txt
  echo 1000 > serial
  echo 1000 > crlnumber
  ```

* Next create a file named `/root/ca-tpf-server/ca-tpf-server.conf` and add the following contents:

  ```sh
  # OpenSSL intermediate CA configuration file.
  # Pieces of this were taken from the following links:
  # http://pki-tutorial.readthedocs.io/en/latest/expert/network-ca.conf.html
  # http://pki-tutorial.readthedocs.io/en/latest/expert/component-ca.conf.html
  # https://jamielinux.com/docs/openssl-certificate-authority/_downloads/root-config.txt

  [ ca ]
  # `man ca`
  default_ca = CA_default

  [ CA_default ]
  ca                = ca-tpf-server
  # Directory and file locations.
  dir               = .
  certs             = $dir/certs
  crl_dir           = $dir/crl
  new_certs_dir     = $dir/newcerts
  database          = $dir/index.txt
  serial            = $dir/serial
  RANDFILE          = $dir/private/.rand
  name_opt          = multiline,-esc_msb,utf8 # Display UTF-8 characters

  # The root key and root certificate.
  private_key       = $dir/private/$ca.key.pem
  certificate       = $dir/certs/$ca.cert.pem

  # For certificate revocation lists.
  crlnumber         = $dir/crlnumber
  crl               = $dir/crl/$ca.crl.pem
  crl_extensions    = crl_ext
  default_crl_days  = 30

  # SHA-1 is deprecated, so use SHA-2 instead.
  default_md        = sha256

  cert_opt          = ca_default
  default_days      = 7300
  preserve          = no
  policy            = policy_strict
  copy_extensions   = copy
  x509_extensions   = server_cert

  [ policy_strict ]
  # The root CA should only sign certificates that match.
  # See the POLICY FORMAT section of `man ca`.
  countryName             = match
  stateOrProvinceName     = optional
  localityName            = optional
  organizationName        = match
  organizationalUnitName  = optional
  commonName              = supplied
  emailAddress            = optional

  [ req ]
  # Options for the `req` tool (`man req`).
  default_bits        = 2048
  distinguished_name  = req_distinguished_name
  string_mask         = utf8only
  utf8                = yes

  # SHA-1 is deprecated, so use SHA-2 instead.
  default_md          = sha256

  [ req_distinguished_name ]
  # See <https://en.wikipedia.org/wiki/Certificate_signing_request>.
  countryName                     = Country Name (2 letter code)
  stateOrProvinceName             = State or Province Name
  localityName                    = Locality Name
  organizationName                = Organization Name
  organizationalUnitName          = Organizational Unit Name
  commonName                      = Common Name
  emailAddress                    = Email Address

  # Optionally, specify some defaults.
  countryName_default             = US
  stateOrProvinceName_default     =
  localityName_default            =
  organizationName_default        = (Your Full Organization Name Here)
  organizationalUnitName_default  = (Project Short/Abbr Name Here) Server Certificate Authority
  commonName_default              = (Short/Abbr Organization Name Here) (Project Short/Abbr Name Here) Server CA
  emailAddress_default            = 

  [ server_cert ]
  # Extensions for server certificates (`man x509v3_config`).
  basicConstraints = CA:FALSE
  subjectKeyIdentifier = hash
  authorityKeyIdentifier = keyid,issuer:always
  keyUsage = critical, digitalSignature, keyEncipherment
  extendedKeyUsage = serverAuth

  [ crl_ext ]
  # Extension for CRLs (`man x509v3_config`).
  authorityKeyIdentifier=keyid:always

  [ ocsp ]
  # Extension for OCSP signing certificates (`man ocsp`).
  basicConstraints = CA:FALSE
  subjectKeyIdentifier = hash
  authorityKeyIdentifier = keyid,issuer
  keyUsage = critical, digitalSignature
  extendedKeyUsage = critical, OCSPSigning
  ```

* Create *private* *TPF* server CA key
  * This will ask for a new password.  This password is also extremely important, as it's the password to your *TPF* server CA, which will be used to sign certificates for nearly all *TPF* VMs.   Always keep all CA passwords somewhere safe!
    * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-CAVM-TPFSERVERCAKEYPASS_** setting value.

  ```sh
  openssl genrsa -aes256 -out private/ca-tpf-server.key.pem 4096
  ```

* After key creation we're fixing the file permissions.

  ```sh
  chmod 400 private/ca-tpf-server.key.pem
  ```

* Next we will create the *certificate signing request* (*CSR*).
  * It will ask for the password we just created.
  * This CA *TPF*-specific.  This CA will reference the *TPF* name.  Therefore, if you are using *TPF* to build a branded system/product and you want to hide *TPF* related names, then, only when specifically instructed below, you may replace *TPF* with your project name, so your project and/or product name is displayed instead of *TPF*.
  * The country and organization name MUST match what was entered above for both the root and *TPF* intermediate CAs.  However the state and locality do not need to match.
  * For *Organizational Unit Name* you should enter a short and/or abbreviated version of your project/brand name, followed by the text *Server Certificate Authority*.  This identifies that the certificates signed and/or generated by this CA are not associated with the Root CA (but are subordinate to it) and are directly associated with one aspect of the specific project.
  * For *Common Name* you should use the following three things, one after another (separated by a space):
    * A short and/or abbreviated version of your organization name (does NOT need to match the full one we just typed in).
    * A short and/or abbreviated version of your project/brand name.
    * The text "Server CA"
    * For example:
      * Short organization name: **NASA** (as opposed to what the acronym *NASA** stands for)
      * Short project/brand name: **ISS** (as opposed to what the acronym **ISS** stands for)
      * This would result in a *Common Name* of: *NASA ISS Server CA*.
  * Then enter the e-mail address of someone who would have knowledge of these CAs.  For an organization with more than one IT staff it would make sense to use a generic alias and not a persons direct e-mail, due to staff turnover.  This e-mail address may be more specific to the *TPF*-related project, if that is applicable.

  ```sh
  openssl req -config ca-tpf-server.conf -new -sha256 -key private/ca-tpf-server.key.pem -out csr/ca-tpf-server.csr.pem
  ```

* Now we need to have our *TPF*-specific intermediate CA sign the *CSR* we just created.
  * Copy the CSR to the tpf intermediate CA CSR dir, then go there.

    ```sh
    cp csr/ca-tpf-server.csr.pem /root/ca-tpf-intermediate/csr
    cd /root/ca-tpf-intermediate
    ```

  * Have the intermediate CA sign the new server CA CSR.
    * Here you will use the password for the *intermediateCA*, **NOT** the *server CA*!!!
    * `openssl ca -config ca-tpf-intermediate.conf -extensions v3_ca -notext -in csr/ca-tpf-server.csr.pem -out newcerts/ca-tpf-server.cert.pem`

  * Now move new signed public cert back to the server CA dir, go there, then fix the file permissions on the new certificate.

    ```sh
    mv newcerts/ca-tpf-server.cert.pem /root/ca-tpf-server/certs
    cd /root/ca-tpf-server
    chmod 444 certs/ca-tpf-server.cert.pem
    ```

* Create what is called a *PEM bundle* or *CA chain*.  This is a file which contains the public *server* CA certificate, the public *Intermediate* CA certificate, as well as the public *Root* CA certificate.  This is useful in situations where you just want to distribute one file as opposed to two or more.  
  * Then fix the permission on the file.

    ```sh
    cat certs/ca-tpf-server.cert.pem ../ca-tpf-intermediate/certs/ca-tpf-intermediate.cert.pem ../ca-org-root/certs/ca-org-root.cert.pem > certs/ca-tpf-server-chain.cert.pem
    chmod 444 certs/ca-tpf-server-chain.cert.pem
    ```

We now have a functional *TPF*-specific CA for specific use with server certs.  This CA is specifically for use with *TPF* and should not be used for anything not related to *TPF*.  This *CA* is specifically to be used for signing / creating certificates, unlike the root and intermediate CAs we created previously.  After creating new VMs, if they will be providing any type of web services and/or other types of communication, we may be using this CA to create certificates for them.

[Return to TOC](#toc)

<a name="tpfca_copycerts"/></a>
### Copy important certificates to *tpf-work*

At this point we have some public certificates we're probably going to make use of in the future.  But, due to *tpf-ca* lacking networking, we should copy these to somewhere more accessible.  Because these are public certificates, there is no concern about where we put them.  For now we will copy them to *tpf-work*, which will have access to all VMs.

* Start a terminal in *dom0*
* Run these commands:
  
  ```sh
  qvm-run --pass-io tpf-ca 'sudo cat /root/ca-org-root/certs/ca-org-root.cert.pem' > ca-org-root.cert.pem
  qvm-run --pass-io tpf-ca 'sudo cat /root/ca-tpf-server/certs/ca-tpf-server-chain.cert.pem' > ca-tpf-server-chain.cert.pem
  qvm-copy-to-vm tpf-work *.pem
  ```

The *ca-org-root.cert.pem* file is for the *top-level* organization root CA.  This will only come into play if you use the CA for non-*TPF* purposes.  But none-the-less if you are installing public keys anywhere, then you might as well install this for future use.

The *ca-tpf-server-chain.cert.pem* file has the public certs for all three CAs.  This will likely only be needed by *TPF* VMs for intra-*TPF* communications.

Now would be a good time to install the *ca-tpf-server-chain.cert.pem* certificate in the *Firefox* web browser in *tpf-work*!  That will let the browser know any HTTPS web server within *TPF* is properly secured and not to issue those annoying warning messages.  See the [Importing SSL/TLS certificates](Track2-Install-Details-Part-3#certimport) in the appendix for generic instructions on installing a certificate.

[Return to TOC](#toc)


<a name="tpfca_autoshutdown"/></a>
### Enable VM automatic shutdown on system shutdown

Qubes has an issue if certain VMs/HVMs are left running during system shutdown.  Therefore, we need a custom way to have it automatically shutdown properly.  We can achieve this via *systemd*.  

* In a terminal in *dom0*:
  * Create a file named `/usr/lib/systemd/user/tpf-ca-hvm-shutdown.service` with the following contents:

      ```
      [Unit]
      # This script ensures that the HVM will be stopped at user logout/shutdown, 
      # otherwise the system will hang on shutdown/reboot.
      Description=Stop the tpf-ca VM on user logout/system shutdown.
      Before=systemd-exit.service

      [Service]
      # This is a oneshot type of service, as we need it to pay attention to our
      # "Before" requirement in the above "Unit" section.  A simple type of service
      # will not do so.
      Type=oneshot
      # We need a dummy program to run at startup, as we're only actually focused on 
      # shutdown.
      ExecStart=/bin/true
      # In order for the service to "stay running" we need to set "RemainAfterExit".
      RemainAfterExit=yes
      # This is what actually shuts down the HVM.
      ExecStop=/bin/sudo /bin/qvm-shutdown tpf-ca --force --wait

      [Install]
      WantedBy=default.target
      ```

  * Then enable these service using this command:
    * ⛔⚠ **_IMPORTANT NOTE!_**  These commands should be executed in the *dom0* terminal when **NOT** in **sudo** nor **su** mode (*i.e., not as root or a user with elevated privileges*)!  This is because the second command needs to run as the *tpfadmin* user itself.

      ```sh
      systemctl --user enable tpf-ca-hvm-shutdown
      systemctl --user start tpf-ca-hvm-shutdown
      ```

[Return to TOC](#toc)


<a name="tpfproxy"/></a>
## Create TPF Proxy VM

[Return to TOC](#toc)


<a name="tpfproxy_clone"/></a>
### Clone stock CentOS HVM to new TPF Proxy VM

* Before we can clone a new HVM from an existing one, we must ensure the one we're copying is not actually running.
  * Shutdown the *tpf-stock_centos_7* HVM.
    * This can be done in one of two ways:
      * From a terminal in *Dom0*:

          ```sh
          qvm-shutdown tpf-stock_centos_7
          ```

      * By right-clicking on the HVM in the *Qubes VM Manager* and selecting *Shutdown VM*.

* From a terminal in *Dom0*:
  * Clone the new HVM named *tpf-proxy* from *tpf-stock_centos_7*

      ```sh
      qvm-clone tpf-stock_centos_7 tpf-proxy
      ```

  * Set the HVM's firewall to *tpf-firewall* and set the HVM label.

      ```sh
      qvm-prefs -s tpf-proxy netvm tpf-firewall
      qvm-prefs -s tpf-proxy label gray
      ```

  * Get the IP address for the new VM:

      ```sh
      qvm-ls -n tpf-proxy
      ```

    * The IP address is in the *ip* column
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-PROXYVM-IP_** setting value.
  * Start the HVM manually (unless you are going to reboot)

      ```sh
      qvm-start tpf-proxy
      ```

[Return to TOC](#toc)


<a name="tpfproxy_net"/></a>
### Configure networking / hostname / hosts

* From within the HVM, log in as the *root* user and perform the following operations.
  * Change the user passwords
    * Because we just cloned the *stock CentOS 7 HVM*, The *root* and *tpf* user passwords are the same.
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), these are the values for the **_TPF-STOCKVM-ROOTPASS_** and **_TPF-STOCKVM-TPFPASS_** settings.
    * Change these passwords:

      ```sh
      passwd root
      ```

        * ⛔⚠ **_IMPORTANT NOTE!_ DO NOT USE THE SAME PASSWORDS!  Each and every VM password should be unique.  Use established best practices here.**
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-PROXYVM-ROOTPASS_** setting value.

      ```sh
      passwd tpf
      ```

        * ⛔⚠ **_IMPORTANT NOTE!_ DO NOT USE THE SAME PASSWORDS!  Each and every VM password should be unique.  Use established best practices here.**
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-PROXYVM-TPFPASS_** setting value.
  * Change the hostname
    * Run the `nmtui` command.  Choose the option to *Set system hostname*.
      * Set the hostname to *proxy.tpf.local*
  * Change the IP address
    * Run the `nmtui` command again.  Choose the option to *Edit a connection*. 
      * Choose the connection *eth0* and then *Edit...*.
      * Change the IP address to the address we found above.  
        * In *IPv4 CONFIGURATION* in *Addresses*
          * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), use the value for the **_TPF-PROXYVM-IP_** setting.
          * ⚠ *Ensure to append `/32` to the end of the IP Address!*
            * ⛔ NOT `/24`, otherwise Qubes networking will have issues!
        * The other information should remain the same.
  * Update the */etc/hosts* file
    * Edit the */etc/hosts* file
      * Change the line for *stock.tpf.local*
        * Change the hostname from *stock* to *proxy* (should be done twice on that line, for each instance of the hostname *stock*).
        * Change the IP address to what we just set up.

* Now reboot the proxy HVM.  
  * ⚠ Qubes doesn't actually allow VMs to be automatically rebooted, so just shut it down, then you'll have to start it again manually.

[Return to TOC](#toc)

<a name="tpfproxy_worknet"/></a>
### Enable networking between *tpf-proxy* and *tpf-work*.

Just like we did previously with *tpf-stock_centos_7* we're going to enable *tpf-work* to talk to *tpf-proxy*.

* Start a new terminal in *tpf-firewall*.
* Edit the file */rw/config/qubes-firewall-user-script*
  * Add the following rules:
    * Don't forget to replace the values for **TPF-WORKVM-IP** and **TPF-STOCKVM-IP** below!
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), these are the **_TPF-WORKVM-IP_** and **TPF-STOCKVM-IP** setting values.

        ```sh
        # Allow tpf-work and tpf-proxy to talk to each other.
        iptables -I FORWARD 2 -s TPF-WORKVM-IP -d TPF-PROXY-IP -j ACCEPT
        iptables -I FORWARD 2 -s TPF-PROXY-IP -d TPF-WORKVM-IP -j ACCEPT
        ```

* Now run the */rw/config/qubes-firewall-user-script* script to enable the rules right now for the current session, as this file only runs on bootup.

    ```sh
    sudo /rw/config/qubes-firewall-user-script
    ```

* The *tpf-work* VM and *tpf-proxy* HVM should now to be able to talk to each other.
* Next we want to add a hostname entry in */etc/hosts* on *tpf-work* for *tpf-proxy*.
  * From a terminal in *tpf-work* edit the */etc/hosts* file.
    * Add a line like the following:
      * Don't forget to replace the value for **TPF-PROXYVM-IP** below!
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is the **_TPF-PROXYVM-IP** setting value.

        ```
        TPF-PROXYVM-IP  proxy.tpf.local proxy
        ```

[Return to TOC](#toc)


<a name="tpfproxy_modsec"/></a>
### Set up ModSecurity

  * Make sure the system is updated

      ```sh
      yum -y update
      ```

  * In order to get the most recent available version of the *OWASP Core Rule Set* we need to install a newer version of *mod_security* than is available in the main CentOS repositories.  Therefore, we'll also install another set of repositories which is widely trusted, maintained by *IUS*...

      ```sh
      yum -y install https://centos7.iuscommunity.org/ius-release.rpm
      ```

  * Make sure Apache is installed and enabled on 443 (HTTPS)

      ```sh
      yum -y install httpd24u httpd24u-mod_ssl 
      systemctl start httpd
      systemctl enable httpd
      firewall-cmd --add-service https
      firewall-cmd --add-service https --permanent
      ```

  * Install mod_security and mod_evasive

      ```sh
      yum -y install httpd24u-mod_security2 mod_evasive
      ```

  * Add *OWASP Core Rule Set* for mod_security

      ```sh
      cd /etc/httpd/modsecurity.d
      git clone https://github.com/SpiderLabs/owasp-modsecurity-crs ./owasp-modsecurity-crs
      cd owasp-modsecurity-crs/
      mv crs-setup.conf.example crs-setup.conf
      mv rules/REQUEST-900-EXCLUSION-RULES-BEFORE-CRS.conf.example rules/REQUEST-900-EXCLUSION-RULES-BEFORE-CRS.conf
      mv rules/RESPONSE-999-EXCLUSION-RULES-AFTER-CRS.conf.example rules/RESPONSE-999-EXCLUSION-RULES-AFTER-CRS.conf
      echo "<IfModule security2_module>
          Include modsecurity.d/owasp-modsecurity-crs/crs-setup.conf
          Include modsecurity.d/owasp-modsecurity-crs/rules/*.conf
      </IfModule>
      " >> /etc/httpd/conf.d/mod_security2.conf
      ```

    * Disable the *OWASP_CRS/PROTOCOL_VIOLATION/IP_HOST* rule (#*920350*) which prohibits accessing a server by it's IP...
      ```
      echo '
      # TPF - Remove rule 920350 - "Host header is a numeric IP address"
      SecRule REQUEST_FILENAME "@beginsWith /" "id:1004,phase:request,pass,nolog,ctl:ruleRemoveById=920350"' >> /etc/httpd/modsecurity.d/owasp-modsecurity-crs/rules/REQUEST-900-EXCLUSION-RULES-BEFORE-CRS.conf
      ```

  * Restart Apache

      ```sh
      systemctl restart httpd
      ```

[Return to TOC](#toc)


<a name="tpfproxy_modproxy"/></a>
### Set up mod_proxy

  * Install *mod_proxy_html*

      ```sh
      yum install -y httpd24u-mod_proxy_html
      ```

  * Create a file named */etc/httpd/conf.d/reverse-proxy.conf* and add the following contents:
    * ⚠ *NOTE:* The *SSLProxyVerify & SSLProxyCheck* items are necessary if the proxy does not recognize the SSL cert of the target machine!
    * ⚠ *NOTE:* The *ProxyPass* and *ProxyPassReverse* entries will be set up later on in this install guide.

      ```
      ProxyRequests Off
      SSLProxyEngine On
      SSLProxyVerify none
      SSLProxyCheckPeerCN off
      SSLProxyCheckPeerName off
      #ProxyPass / https://TARGETSERVER/
      #ProxyPassReverse / https://TARGETSERVER/
      ```

  * Copy template file */usr/share/doc/httpd24u-2.*/proxy-html.conf* to */etc/httpd/conf.d/*

      ```sh
      cp /usr/share/doc/httpd24u-2.*/proxy-html.conf /etc/httpd/conf.d/
      ```

  * Restart Apache

      ```sh
      systemctl restart httpd
      ```

[Return to TOC](#toc)


<a name="tpfproxy_autostart"/></a>
### Enable VM autostart on boot and crash

Because this VM is custom we need a custom way to have it automatically start on boot, restart automatically on failure/crash, and shutdown properly.  We can achieve this via *systemd*.  

Unfortunately, for several reasons related to how services/sessions in Qubes work, we need to create separate systemd service files for startup and shutdown in order to ensure reliable operation.  In particular we need to create a systemd timer to ensure the HVM does not start until the GUI is fully up and running.

* In a terminal in *dom0*:
  * Create a file named `/usr/lib/systemd/system/tpf-proxy-hvm-startup.service` with the following contents:

      ```
      [Unit]
      Description=Start the tpf-proxy HVM, restart on HVM crash/shutdown.
      # We require (and start after) user-1000.slice because that's the user
      # (tpfadmin) that is set for autologin. We also want to make sure the
      # lightdm.service is running.
      After=user-1000.slice lightdm.service
      Requires=user-1000.slice lightdm.service
      
      [Service]
      # This is a forking type process, NOT oneshot NOR simple.
      Type=forking
      # We need to set a DISPLAY or the HVM won't show up on the GUI.
      Environment=DISPLAY=:0
      ExecStart=/bin/qvm-start tpf-proxy
      # We need to specify a dummy handler for ExecStop, as we handle HVM shutdown in 
      # a systemd user service, so we do not want this service to potentially mess 
      # with that.
      ExecStop=/bin/true
      # We want this service to monitor the HVM and restart it if it crashes or shuts 
      # down.
      Restart=always
      # We need a high value here to ensure the HVM doesn't attempt to restart during 
      # system shutdown.
      RestartSec=120
      # We are monitoring the PID of the following process/file, NOT the status of
      # the qvm-start process itself.
      PIDFile=/var/run/qubes/qubesdb.tpf-proxy.pid
      
      [Install]
      WantedBy=graphical.target
      ```

  * Create a file named `/usr/lib/systemd/system/tpf-proxy-hvm-startup.timer` with the following contents:

      ```
      [Unit]
      Description=Start the tpf-proxy HVM with a timer, ensuring it starts when the GUI has been fully loaded.
      # We require (and start after) user-1000.slice because that's the user
      # (tpfadmin) that is set for autologin.  We also want to make sure the
      # lightdm.service is running.
      After=user-1000.slice lightdm.service
      Requires=user-1000.slice lightdm.service
      
      [Timer]
      # Let's give the GUI 20 seconds to start and settle before we attempt to start
      # our HVM.
      OnActiveSec=20
      # This is the HVM systemd service we want to start.
      Unit=tpf-proxy-hvm-startup.service
      
      [Install]
      WantedBy=graphical.target
      ```

  * Create a file named `/usr/lib/systemd/user/tpf-proxy-hvm-shutdown.service` with the following contents:

      ```
      [Unit]
      # This script ensures that the HVM will be stopped at user logout/shutdown, 
      # otherwise the system will hang on shutdown/reboot.
      Description=Stop the tpf-proxy VM on user logout/system shutdown.
      Before=systemd-exit.service

      [Service]
      # This is a oneshot type of service, as we need it to pay attention to our
      # "Before" requirement in the above "Unit" section.  A simple type of service
      # will not do so.
      Type=oneshot
      # We need a dummy program to run at startup, as we're only actually focused on 
      # shutdown.
      ExecStart=/bin/true
      # In order for the service to "stay running" we need to set "RemainAfterExit".
      RemainAfterExit=yes
      # This is what actually shuts down the HVM.
      ExecStop=/bin/sudo /bin/qvm-shutdown tpf-proxy --force --wait

      [Install]
      WantedBy=default.target
      ```

  * Then enable these service using this command:
    * ⛔⚠ **_IMPORTANT NOTE!_**  These commands should be executed in the *dom0* terminal when **NOT** in **sudo** nor **su** mode (*i.e., not as root or a user with elevated privileges*)!  This is because the second command needs to run as the *tpfadmin* user itself.

      ```sh
      systemctl enable tpf-proxy-hvm-startup.timer
      systemctl --user enable tpf-proxy-hvm-shutdown
      systemctl --user start tpf-proxy-hvm-shutdown
      ```

[Return to TOC](#toc)


<a name="tpfkc"/></a>
## Create TPF Keycloak VM

[Return to TOC](#toc)


<a name="tpfkc_clone"/></a>
### Clone stock CentOS HVM to new TPF Keycloak VM

* From a terminal in *Dom0*:
  * Clone the new HVM named *tpf-keycloak* from *tpf-stock_centos_7*

      ```sh
      qvm-clone tpf-stock_centos_7 tpf-keycloak
      ```

  * Set the HVM's firewall to *tpf-firewall* and set the HVM label.

      ```sh
      qvm-prefs -s tpf-keycloak netvm tpf-firewall
      qvm-prefs -s tpf-keycloak label gray
      ```

  * Get the IP address for the new VM:

      ```sh
      qvm-ls -n tpf-keycloak
      ```

    * The IP address is in the *ip* column
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-KCVM-IP_** setting value.
  * Start the HVM manually (unless you are going to reboot)

      ```sh
      qvm-start tpf-keycloak
      ```


[Return to TOC](#toc)


<a name="tpfkc_net"/></a>
### Configure networking / hostname / hosts

* From within the HVM, log in as the *root* user and perform the following operations.
  * Change the user passwords
    * Because we just cloned the *stock CentOS 7 HVM*, The *root* and *tpf* user passwords are the same as those used in that HVM (*stock CentOS 7 HVM*).
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), these are the values for the **_TPF-STOCKVM-ROOTPASS_** and **_TPF-STOCKVM-TPFPASS_** settings.
    * Change these passwords:
      * `passwd root`
        * ⛔⚠ **_IMPORTANT NOTE!_ DO NOT USE THE SAME PASSWORDS!  Each and every VM password should be unique.  Use established best practices here.**
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-KCVM-ROOTPASS_** setting value.
      * `passwd tpf`
        * ⛔⚠ **_IMPORTANT NOTE!_ DO NOT USE THE SAME PASSWORDS!  Each and every VM password should be unique.  Use established best practices here.**
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-KCVM-TPFPASS_** setting value.
  * Change the hostname
    * Run the `nmtui` command.  Choose the option to *Set system hostname*.
      * Set the hostname to *keycloak.tpf.local*
  * Change the IP address
    * Run the `nmtui` command again.  Choose the option to *Edit a connection*. 
      * Choose the connection *eth0* and then *Edit...*.
      * Change the IP address to the address we found above.  
        * In *IPv4 CONFIGURATION* in *Addresses*
          * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), use the value for the **_TPF-KCVM-IP_** setting.
          * ⚠ *Ensure to append `/32` to the end of the IP Address!*
            * ⛔ NOT `/24`, otherwise Qubes networking will have issues!
        * The other information should remain the same.
  * Update the */etc/hosts* file
    * Edit the */etc/hosts* file
      * Change the line for *stock.tpf.local*
        * Change the hostname from *stock* to *keycloak* (should be done twice on that line, for each instance of the hostname *stock*).
        * Change the IP address to what we just set up.
      * Also add a new line for *proxy.tpf.local*
        * Ensure to point at the correct IP address for the *tpf-proxy* HVM.
          * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is the **_TPF-PROXYVM-IP_** setting value.
* Now reboot the keycloak HVM.  
  * ⚠ Qubes doesn't actually allow VMs to be automatically rebooted, so just shut it down, then you'll have to start it again manually.

[Return to TOC](#toc)


<a name="tpfkc_worknet"/></a>
### Enable networking between *tpf-keycloak* and *tpf-work* and *tpf-proxy*.

Just like we did previously with *tpf-stock_centos_7* we're going to enable *tpf-work* and *tpf-proxy* to talk to *tpf-keycloak*.

* Start a new terminal in *tpf-firewall*.
* Edit the file */rw/config/qubes-firewall-user-script*
  * Add the following rules:
    * Don't forget to replace the values for **TPF-WORKVM-IP**, **TPF-PROXYVM-IP**, and **TPF-KCVM-IP** below!
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), these are the **_TPF-WORKVM-IP_**, **TPF-PROXYVM-IP**, AND **TPF-KCVM-IP** setting values.

        ```sh
        # Allow tpf-work and tpf-keycloak to talk to each other.
        iptables -I FORWARD 2 -s TPF-WORKVM-IP -d TPF-KCVM-IP -j ACCEPT
        iptables -I FORWARD 2 -s TPF-KCVM-IP -d TPF-WORKVM-IP -j ACCEPT
        # Allow tpf-proxy and tpf-keycloak to talk to each other.
        iptables -I FORWARD 2 -s TPF-PROXYVM-IP -d TPF-KCVM-IP -j ACCEPT
        iptables -I FORWARD 2 -s TPF-KCVM-IP -d TPF-PROXYVM-IP -j ACCEPT
        ```

* Now run the */rw/config/qubes-firewall-user-script* script to enable the rules right now for the current session, as this file only runs on bootup.

    ```sh
    sudo /rw/config/qubes-firewall-user-script
    ```

* The *tpf-work* VM and *tpf-keycloak* and *tpf-proxy* HVMs should now to be able to talk to each other.
* Next we want to add a hostname entry in */etc/hosts* on *tpf-work* for *tpf-keycloak*.
  * From a terminal in *tpf-work* edit the */etc/hosts* file.
    * Add a line like the following:
      * Don't forget to replace the value for **TPF-KCVM-IP** below!
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is the **_TPF-KCVM-IP_** setting value.

        ```
        TPF-KCVM-IP  keycloak.tpf.local keycloak
        ```

* Now we need to do the same thing in */etc/hosts* on *tpf-proxy* for *tpf-keycloak*.
  * From a terminal in *tpf-proxy* edit the */etc/hosts* file.
    * Add a line like the following:
      * Don't forget to replace the value for **TPF-KCVM-IP** below!
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is the **_TPF-KCVM-IP_** setting value.

        ```
        TPF-KCVM-IP  keycloak.tpf.local keycloak
        ```

[Return to TOC](#toc)


<a name="tpfkc_ssl"/></a>
### Create SSL/TLS certificate for this server

The Keycloak server does not run traditional *Apache* web server, instead it uses the *Wildfly* platform.   Regardless, it can make use of an SSL/TLS certificate.  We've already set up our own CA for generating SSL/TLS certificates for our servers, so we can go ahead and generate the certificate to be used.

**_IMPORTANT NOTES:_** For the rest of this section, *target server* refers to the *Keycloak* VM.

* On *tpf-keycloak* as the *root* user...
  * Move to the */etc/pki/tls/* directory, where *SSL/TLS* certs are made/stored.

    ```sh
    cd /etc/pki/tls/
    ```

  * Generate private key and fix the file permission
    * This will not ask for a password.  Certs used for servers should not require a password, otherwise the server will fail to automatically start on reboot without assistance.

    ```sh
    openssl genrsa -out private/keycloak.tpf.local.key.pem 2048
    chmod 400 private/keycloak.tpf.local.key.pem
    ```

  * Generate *Certificate Signing Request* (*CSR*)
    * The country, state, locality, and organization name MUST match what was entered above for the *top-level* organization Root CA.
    * For *Organizational Unit Name* use `TPF` - This is for intra-*TPF* use only and will not be viewed by any end-users.
    * For *Common Name* use `keycloak.tpf.local`
    * Then enter the e-mail address of someone who would have knowledge of these CAs.  For an organization with more than one IT staff it would make sense to use a generic alias and not a persons direct e-mail, due to staff turnover.  This e-mail address may be more specific to the *TPF*-related project, if that is applicable.

    ```sh
    openssl req -config openssl.cnf -key private/keycloak.tpf.local.key.pem -new -sha256 -out certs/keycloak.tpf.local.csr.pem
    ```

  * Fix the file permission of the CSR

    ```sh
    chmod 444 certs/keycloak.tpf.local.csr.pem
    ```

* Next we need to copy our CSR to the *tpf-ca*.  Recall that the *tpf-ca* does not have any networking!  Therefore we must use *Qubes* utilities to copy the file.  This process is somewhat tedious, as it involves shuffling around files between multiple VMs.  But it is a a safe way of doing things, as keeping the *CA* away from networking is extremely important!
  * Qubes is not able to directly copy files to/from *tpf-keycloak*.  We must use an intermediary.  We will use *tpf-work*, as *tpf-work* is able to *SSH/SCP* files to/from *tpf-keycloak*, and Qubes is able to talk to *tpf-work*.
  * Still on *tpf-keycloak* we need to copy our CSR to a publically accessible directory, we'll use `/tmp`.

    ```sh
    cp /etc/pki/tls/certs/keycloak.tpf.local.csr.pem /tmp
    ```

  * Start a terminal in *tpf-work*
  * Copy the file to *tpf-work* from *tpf-keycloak* via *scp*

    ```sh
    scp tpf@keycloak:/tmp/keycloak.tpf.local.csr.pem .
    ```

  * Start a terminal in *dom0*
  * Ensure that the *tpf-ca* VM is running...

    ```sh
    qvm-start tpf-ca
    ```

  * Now copy our file from *tpf-keycloak* to *tpf-ca*

    ```sh
    qvm-run --pass-io tpf-work 'sudo cat /home/user/keycloak.tpf.local.csr.pem' > keycloak.tpf.local.csr.pem
    qvm-copy-to-vm tpf-ca keycloak.tpf.local.csr.pem
    \rm -f keycloak.tpf.local.csr.pem
    ```

* Next open a terminal on *tpf-ca* and become the *root* user...
  * First move the CSR to the *TPF* server CA CSR directory, then go there...

    ```sh
    mv /home/user/QubesIncoming/dom0/keycloak.tpf.local.csr.pem ~/ca-tpf-server/csr
    cd ~/ca-tpf-server
    ```

  * Have the *TPF* server CA sign the CSR
    * You will be asked for the *TPF* server CA password.
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is the value for the  for the **_TPF-CAVM-TPFSERVERCAKEYPASS_** setting.

    ```sh
    openssl ca -config ca-tpf-server.conf -extensions server_cert -notext -in csr/keycloak.tpf.local.csr.pem -out newcerts/keycloak.tpf.local.cert.pem
    ```

  * Fix the permission of the new public certificate and verify it has a valid chain of trust by comparing it with the *TPF* server CA chain.
    * It should say *OK* when finished!

    ```sh
    chmod 444 newcerts/keycloak.tpf.local.cert.pem
    openssl verify -CAfile certs/ca-tpf-server-chain.cert.pem newcerts/keycloak.tpf.local.cert.pem
    ```

* Next we need to copy our signed public certificate back to *tpf-keycloak*.  We must do this through the *tpf-work* VM.
  * Switch back to the terminal in *dom0*
  * Copy our file from *tpf-ca* to *tpf-work* then remove both the *CSR* and public cert from *tpf-work*

    ```sh
    qvm-run --pass-io tpf-ca 'sudo cat /root/ca-tpf-server/newcerts/keycloak.tpf.local.cert.pem' > keycloak.tpf.local.cert.pem
    qvm-copy-to-vm tpf-work keycloak.tpf.local.cert.pem
    \rm -f keycloak.tpf.local.csr.pem keycloak.tpf.local.cert.pem
    ```
  * Switch back to the terminal in *tpf-work*
    * *SCP* the file to *tpf-keycloak*

      ```sh
      scp QubesIncoming/dom0/keycloak.tpf.local.cert.pem tpf@keycloak:/tmp
      ```

    * Then remove the CSR and certificate files from *tpf-work*:

      ```sh
      \rm -f QubesIncoming/dom0/keycloak.tpf.local.cert.pem keycloak.tpf.local.csr.pem
      ```

* Finally we need to switch back to *tpf-keycloak* and put the files where they belong.
  * Switch back to *tpf-keycloak* as the root user...
  * Move the signed public certificate to `/etc/pki/tls/certs` and fix it's file permission.

    ```sh
    cd /etc/pki/tls
    mv /tmp/keycloak.tpf.local.cert.pem certs
    chmod 444 certs/keycloak.tpf.local.cert.pem
    ```
  
  * Go to the `/etc/pki/tls/private` directory then make a backup of the current private key

    ```sh
    cd /etc/pki/tls/private
    \mv -f localhost.key localhost.key.old01
    chmod 400 localhost.key.old01
    ```

  * Link the new private key localhost.key, and fix permissions

    ```sh
    ln -s keycloak.tpf.local.key.pem localhost.key
    chmod 400 localhost.key keycloak.tpf.local.key.pem
    ```

  * Go to the `/etc/pki/tls/certs` directory then make a backup of the current public cert

    ```sh
    cd /etc/pki/tls/certs
    \mv -f localhost.crt localhost.crt.old01
    chmod 400 localhost.crt.old01
    ```

  * Link the new public cert to localhost.crt, and fix permissions

    ```sh
    ln -s keycloak.tpf.local.cert.pem localhost.crt
    chmod 400 localhost.crt keycloak.tpf.local.cert.pem
    chown root:root localhost.crt keycloak.tpf.local.cert.pem
    ```

The new private key and public certificates are now installed and available for use.

[Return to TOC](#toc)


<a name="tpfkc_kc"/></a>
### Set up Keycloak

* From within the HVM, log in as the *root* user and perform the following operations.
  * Make sure the system is updated

      ```sh
      yum -y update
      ```

  * Install & configure mariadb (mysql) and the JDBC driver

      ```sh
      yum install -y mariadb mariadb-server mysql-connector-java
      systemctl start mariadb
      systemctl enable mariadb
      ```

  * Remove extra *MySQL* root users, change root user password, change root username to *tpfadmin*, and add a user named *tpfbackup* for backups (read-only):
    * Replace *TPF-KCVM-MYSQLPASS* and *TPF-KCVM-BKUPMYSQLPASS* below with the new passwords you want.
      * ⛔⚠ **_DO NOT USE THE SAME PASSWORDS!!!_**
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-KCVM-MYSQLPASS_** and **_TPF-KCVM-BKUPMYSQLPASS_** setting values.

        ```sh
        mysql mysql
        DELETE FROM user WHERE user='root' AND host!='localhost';
        SET PASSWORD FOR 'root'@'localhost' = PASSWORD('TPF-KCVM-MYSQLPASS');
        UPDATE user SET user='tpfadmin' WHERE user='root' AND host='localhost';
        CREATE USER 'tpfbackup'@'localhost' IDENTIFIED BY 'TPF-KCVM-BKUPMYSQLPASS';
        GRANT SELECT,LOCK TABLES ON keycloak.* TO 'tpfbackup'@'localhost';
        FLUSH PRIVILEGES;
        CREATE DATABASE keycloak;
        quit
        ```

    * ⚠ NOTE: When you want to access MySQL in the future, you must do so like this:
      * When it asks for the password you must enter the *TPF-KCVM-MYSQLPASS* you set up above.

          ```sh
          mysql -u tpfadmin -p
          ```

  * Obtain Keycloak STANDALONE distribution file
    * Start a browser in *tpf-work* and do the following:
      * Go to [Keycloak website](http://www.keycloak.org) - [downloads page](http://www.keycloak.org/downloads.html)
        * Download the *Server - Standalone server distribution - TAR.GZ*  file.
    * Now start a terminal in *tpf-work* and transfer the file we just downloaded to to the *tpf-keycloak* HVM (via *ssh/scp*).
  * On the Keycloak server, untar the distribution file into /opt

      ```sh
      tar -xzf keycloak-*.tar.gz -C /opt
      ```

    * Create link to /opt/keycloak

        ```sh
        ln -s /opt/keycloak* /opt/keycloak
        ```

    * If this fails, it might be due to having the *.tar.gz* file in the current directory.  You may need to re-issue the above command but replace `keycloak*` with the actual full directory name.
  * Go into the Keycloak distribution directory

      ```sh
      cd /opt/keycloak
      ```

  * Set up MySQL JDBC config
    * Make a new directory and copy the MySQL JDBC driver .jar file to it.

        ```sh
        mkdir modules/system/layers/keycloak/org/mysql
        mkdir modules/system/layers/keycloak/org/mysql/main
        cd modules/system/layers/keycloak/org/mysql/main
        cp /usr/share/java/mysql-connector-java.jar .
        ```

    * Create a file named module.xml in the mysql/main dir and add these contents:

        ```xml
        <?xml version="1.0" ?>
        <module xmlns="urn:jboss:module:1.3" name="org.mysql">

            <resources>
                <resource-root path="mysql-connector-java.jar"/>
            </resources>

            <dependencies>
                <module name="javax.api"/>
                <module name="javax.transaction.api"/>
             </dependencies>
        </module>
        ```

  * Go back to the main directory of the Keycloak distribution

      ```sh
      cd /opt/keycloak
      ```

  * Edit the *file /opt/keycloak/standalone/configuration/standalone.xml*
    * Find this section (search for *org.h2.jdbcx*):

        ```xml
        <drivers>
            <driver name="h2" module="com.h2database.h2">
                <xa-datasource-class>org.h2.jdbcx.JdbcDataSource</xa-datasource-class>
            </driver>
        ```

    * Between `<drivers>` and `<driver...>` add this:

        ```xml
        <driver name="mysql" module="org.mysql">
            <xa-datasource-class>org.mysql.Driver</xa-datasource-class>
        </driver>
        ```

    * Next find this line (search for *KeycloakDS*):

        ```xml
        <datasource jndi-name="java:jboss/datasources/KeycloakDS" pool-name="KeycloakDS" enabled="true" use-java-context="true">
        ```

      * Modify the next two lines to read:

          ```xml
          <connection-url>jdbc:mysql://localhost/keycloak</connection-url>
          <driver>mysql</driver>
          ```

      * Immediately under that there is a `<security>` section then two lines for user-name and password.
        * Modify these to reflect our modified MySQL user/password:
          * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), use the value for the **_TPF-KCVM-MYSQLPASS_** setting.

            ```xml
            <user-name>tpfadmin</user-name>
            <password>TPF-KCVM-MYSQLPASS</password>
            ```

  * Change the network address
    * Edit the file /opt/keycloak/standalone/configuration/standalone.xml
      * Find the following line (search for `address:127.0.0.1` - **NOT** the `management` line!):

          ```xml
          <inet-address value="${jboss.bind.address:127.0.0.1}"/>
          ```

      * And change `127.0.0.1` to `0.0.0.0`.
  * Set up SSL for HTTPS
    * Here we're going to import the SSL/TLS certificate we created in a previous section for keycloak.tpf.local.
    * Before we can import the certificates, we must put them in a format that Wildfly is capable of importing.
      * For the export password, create a password. Then enter it again.  This password will be used here as well as for the keystore we're going to create shortly.
        * 📝 If you're using the track2 settings cheat sheet, write this down for the TPF-KCVM-KCKEYSTOREPASS setting value.

      ```sh
      cd /etc/pki/tls
      openssl pkcs12 -export -name localhost -in certs/keycloak.tpf.local.cert.pem -inkey private/keycloak.tpf.local.key.pem > private/keycloak.tpf.local.p12
      ```

    * Fix the file permissions on this file.

      ```sh
      chmod 400 private/keycloak.tpf.local.p12
      ```

    * Now move to the Wildfly configuration directory `/opt/keycloak/standalone/configuration` and create a new keystore by importing the SSL/TLS certs we just exported.
      * This will ask you for a new password for the keystore, then it will ask for the password of the file we just created.  Use the same password for all, as this is all for the same purpose.

      ```sh
      cd /opt/keycloak/standalone/configuration
      keytool -importkeystore -srckeystore /etc/pki/tls/private/keycloak.tpf.local.p12 -destkeystore keycloak.jks
      ```

    * Edit the file */opt/keycloak/standalone/configuration/standalone.xml*
      * Search for the first instance of `<security-realms>` and add the following directly below it (above whatever line was under it):
        * Ensure to replace *TPF-KCVM-KCKEYSTOREPASS* below with the key store pass set up above when we generated the keystore.
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), use the value for the **_TPF-KCVM-KCKEYSTOREPASS_** setting.

            ```xml
            <security-realm name="UndertowRealm">
                <server-identities>
                    <ssl>
                        <keystore path="keycloak.jks" relative-to="jboss.server.config.dir" keystore-password="TPF-KCVM-KCKEYSTOREPASS" />
                    </ssl>
                </server-identities>
            </security-realm>
            ```

      * Now search for `default-server`.  Directly below that line, above the `http-listener` line, add this line:

          ```xml
          <https-listener name="https" socket-binding="https" security-realm="UndertowRealm"/>
          ```

        * There may or may not be another line which begins with *https-listener*, if there is, delete that line!  *NOT the one we just added*!

      * ⚠ NOTE: **Keycloak Version 2.2.x and _newer_ only!**
        * Edit the file */opt/keycloak/standalone/configuration/standalone.xml*
        * Find the section below (search for *HttpClient*):

            ```xml
            <spi name="connectionsHttpClient">
                <provider name="default" enabled="true"/>
            </spi>
            ```

        * Replace *the entire section above* with this:
            * ⚠ NOTE:  Ensure to replace the value of TPF-KCVM-KCKEYSTOREPASS!
              * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), use the value for the **_TPF-KCVM-KCKEYSTOREPASS_** setting.

            ```xml
            <spi name="connectionsHttpClient">
                <provider name="default" enabled="true">
                    <properties>
                        <property name="client-keystore" value="${jboss.home.dir}/standalone/configuration/keycloak.jks"/>
                         <property name="client-keystore-password" value="TPF-KCVM-KCKEYSTOREPASS"/>
                         <property name="client-key-password" value="TPF-KCVM-KCKEYSTOREPASS"/>
                    </properties>
                </provider>
            </spi>
            <spi name="truststore">
                <provider name="file" enabled="true">
                    <properties>
                        <property name="file" value="${jboss.home.dir}/standalone/configuration/keycloak.jks"/>
                        <property name="password" value="TPF-KCVM-KCKEYSTOREPASS"/>
                        <property name="hostname-verification-policy" value="WILDCARD"/>
                        <property name="disabled" value="false"/>
                    </properties>
                </provider>
            </spi>
            ```

  * Add firewall rules for Keycloak HTTPS interface (8443 & HTTPS/443)

      ```sh
      firewall-cmd --add-port 8443/tcp
      firewall-cmd --add-port 8443/tcp --permanent
      firewall-cmd --add-service https
      firewall-cmd --add-service https --permanent
      ```

  * Set the system to redirect port 443 (*normal HTTPS*) to 8443 (Keycloak HTTPS).  Keycloak does not run as a privileged user (i.e., *root*), so it cannot run on a port lower than 1024.  But we don't want to be confused by messing with a strange *8443* port.
      * Add this line to */etc/rc.local*

          ```sh
          iptables -t nat -A PREROUTING -p tcp --dport 443 -j REDIRECT --to-port 8443
          ```

      * Now execute */etc/rc.local* so the above command runs...

          ```sh
          /etc/rc.local
          ```

  * Boot the server

      ```sh
      /opt/keycloak/bin/standalone.sh
      ```

      * This will show a bunch of items and finally should let you know on which IP and port it's listening.
        * ⛔ If you see any RED errors, they MUST be fixed before continuing!!!
        * ⛔⚠ **_IMPORTANT NOTE!_** If the last message on the screen is about *SQL* then **_YOU MUST WAIT!_**  It is in the process of loading the database with the initial data.  If you cancel this process, you will need to delete the database *keycloak* and create a new blank one, then restart Keycloak, and wait all over again!
      * If the server started successfully, you should be able to access it by starting a web browser in the *tpf-work* VM and going to the following URL `https://keycloak`
        * You will see an error about *Insecure Connection* because we just created our own *self-signed* SSL cert.  This is OK.
          * Usually in Firefox you can click the *Advanced* button, then scroll down and hit the *Add Exception* button, then hit the *Confirm Security Exception* button. 
      * 👍 If you get to the page and it complains about needing an admin user, THIS IS GOOD.  Continue following these instructions...
  * Stop the server
    * Press CTRL-C on the terminal running the server and it will stop.
  * Add the admin user

      ```sh
      /opt/keycloak/bin/add-user-keycloak.sh -r master --user admin -p TPF-KCVM-KCADMINPASS
      ```

      * *TPF-KCVM-KCADMINPASS* is the new admin user password.
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-KCVM-KCADMINPASS_** setting value.
        * ⚠ NOTE:  Do NOT use the add-user.sh script!
  * Boot the server again

      ```sh
      /opt/keycloak/bin/standalone.sh
      ```

* Now, via the web browser...
  * You should now be able to go to the URL `https://keycloak` again, and it should no longer complain about the admin user.
  * Click on the *Administration Console* link.
    * Log in using the `admin` user and *TPF-KCVM-KCADMINPASS* we just created.
  * Click on *Events* under *Manage* on the left-hand side menu.
    * Click the *Config* tab near the top.
      * Click in the *Event Listeners* box in the open white space after 'jboss-logging'.
        * A drop-down list should appear with an option for 'email'.  
        * Click on 'email', which should add it now after 'jboss-logging'.
      * Under *Login Events Settings* set *Save Events* to `ON`.
      * Under *Admin Events Settings* set *Save Events* to `ON`.
      * Click the *Save* button in the lower-right hand corner
  * Add a new realm / initial setup.
    * In the admin console, hover the mouse over the left-most instance of the word *Master* (in the left-hand side gray section, not on the right-hand side white section).
    * A button should pop up which reads *Add realm*.  Click it.
      * This may ask you to log in again, for security.
    * You should now be at a screen titled *Add realm*.
    * In the *Name* field, enter a name for the realm.
      * For testing, you can simply use `TPF` (case sensitive!).
      * We will refer to this as TPF-KCVM-KCREALM
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-KCVM-KCREALM_** setting value.
      * ⚠ NOTE: For production use, this is an extremely important setting.  Please give it some thought.
      * ⚠ NOTE: This is a string.  It can be anything, not sure of length or case sensitivity.
      * ⚠ NOTE: Keep it *short* and *to the point*!
    * Click the *Create* button.
    * You should now be at a screen which is titled after the name of your realm.
    * Here you may enter values for *Display name* and *HTML Display name*, or you can leave them blank.  
      * This is an opportunity to make the name a  little more descriptive.
    * Click the *Login* tab near the top
      * In the *Require SSL* drop-down box, select the *all requests* option.
      * Click the *Save* button.
    * Click the *Cache* tab near the top.
      * For each of the items on this page click the *Clear* button to the right of them.
    * Click the *Email* tab near the top.
      * Set up the an e-mail address/login for this Keycloak server to use when sending e-mails.
      * If using *GMail*:
        * Host: `smtp.gmail.com`
        * Port: `587`
        * From:  The *GMail* e-mail address
        * Enable StartTLS: `ON`
        * Enable Authentication: `ON`
        * Enter username (GMail e-mail address, again)
        * Enter password (GMail password for this GMail e-mail)
        * Click the *Save* button.
      * ⛔⚠ **_IMPORTANT NOTE!_** If the above setup fails to send e-mails, you may want to try changing these settings:
        * Port: `465`
        * Enable SSL: `ON`
        * Enable StartTLS: `OFF`
    * Click on Events under Manage on the left-hand side menu.
      * Click the Config tab near the top.
        * Click in the *Event Listeners* box in the open white space after 'jboss-logging'.
          * A drop-down list should appear with an option for 'email'.  
          * Click on 'email', which should add it now after 'jboss-logging'.
        * Under *Login Events Settings* set Save Events to `ON`.
        * Under *Admin Events Settings* set Save Events to `ON`.
        * Click the *Save* button in the lower-right hand corner
    * Click on *Users* under *Manage* on the left-hand side menu.
      * Click the *Add user* on the right-hand side near the top.
      * Create a user named *tpf*.
        * Enter *tpf* in the *username* field.
        * Click in the *Required User Actions* textbox.
          * Select *Update Password*
        * Click the *Save* button at the bottom.
        * Click on the *Credentials* tab near the top.
        * Create a temporary password then click the red *Reset password* button.
          * Click the red *Change password* button on the pop-up warning.
    * **_If you wish to allow user self-registration_**:
      * Click on *Realm Settings* under *Configure* on the left-hand side menu.
      * Click the *Login* tab near the top.
      * Set *User Registration* to *ON*.
      * **_If you wish to require e-mail verification of users_**:
        * ⚠ NOTE:  This requires an outgoing e-mail account to be set up!  (*This was covered in an above section*)
        Set *Verify email* to *ON*.
      * **_If you wish to allow users to recover their account / reset their password via e-mail:_**:
        * ⚠ NOTE:  This requires an outgoing e-mail account to be set up!  (*This was covered in an above section*)
        Set *Forgot password* to *ON*.
      * Click the *Save* button near the bottom.
* Back in the Keycloak HVM command-line terminal...
  * Stop the Keycloak server
    * Press CTRL-C on the terminal in the HVM from which the server was launched.
  * Create *SystemD* control files so Keycloak starts as a service
    * Create keycloak user and group

        ```sh
        groupadd -r keycloak
        useradd -r -g keycloak -d /opt/keycloak -s /sbin/nologin keycloak
        ```

    * Fix */opt/keycloak* file ownership/group

        ```sh
        chown -R keycloak:keycloak /opt/keycloak*
        ```

    * Configure *systemd*
      * Two of these files need every instance of (lower-case ONLY) `wildfly` replaced with `keycloak`
        * This is to help differentiate a Keycloak server instance from another instance of an app using the WildFly server environment.

          ```sh
          mkdir /etc/keycloak
          cp /opt/keycloak/docs/contrib/scripts/systemd/wildfly.conf /etc/keycloak/keycloak.conf
          sed 's/wildfly/keycloak/g' /opt/keycloak/docs/contrib/scripts/systemd/wildfly.service > /etc/systemd/system/keycloak.service
          sed 's/wildfly/keycloak/g' /opt/keycloak/docs/contrib/scripts/systemd/launch.sh > /opt/keycloak/bin/launch.sh
          chmod +x /opt/keycloak/bin/launch.sh
          ```

    * Enable & start the keycloak service

        ```sh
        systemctl enable keycloak.service
        systemctl start keycloak.service
        ```

    * Ensure keycloak is now running (i.e., access it via browser at the URL listed previously)
      * If it is not running, try these troubleshooting tips:
        * run `journalctl -xe` to see if there is anything helpful in there.
        * Edit */opt/keycloak/bin/launch.sh*
          * On the line where *standalone.sh* is run append the following:
            * `1>/tmp/keycloak1.txt 2>/tmp/keycloak2.txt`
          * Then restart the service.  The output of the Wildfly(Keycloak) server should be in the above two files.
  * ⚠ NOTE: You can now access the realm-specific login page via this URL using the web browser from the *tpf-work* domain:
    * `https://keycloak/auth/admin/TPF-KCVM-KCREALM/console`
      * Don't forget to replace TPF-KCVM-KCREALM with the correct realm name (_this **IS** case sensitive!_).
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is the **_TPF-KCVM-KCREALM_** setting value.
    * You can now log in using the *tpf* user we created for this realm.  You will be asked to create a new  password since we only assigned a temporary password.
      * Upon login you may see a page stating *Forbidden* and *You don't have access to the requested resource.*.  This is OK.  Normally users wouldn't log in via this page directly except to modify their own settings.  This can be done by clicking the user icon in the upper-right hand corner of the screen then selecting *Manage account*.
      * To log out, clicking the user icon in the upper-right hand corner of the screen then selecting *Sign Out*.
        * If there is no user icon, it may instead just read *Sign Out*.

[Return to TOC](#toc)


<a name="tpfkc_autostart"/></a>
### Enable VM autostart on boot and crash

Because this VM is custom we need a custom way to have it automatically start on boot, restart automatically on failure/crash, and shutdown properly.  We can achieve this via *systemd*.  

Unfortunately, for several reasons related to how services/sessions in Qubes work, we need to create separate systemd service files for startup and shutdown in order to ensure reliable operation.  In particular we need to create a systemd timer to ensure the HVM does not start until the GUI is fully up and running.

* In a terminal in *dom0*:
  * Create a file named `/usr/lib/systemd/system/tpf-keycloak-hvm-startup.service` with the following contents:

      ```
      [Unit]
      Description=Start the tpf-keycloak HVM, restart on HVM crash/shutdown.
      # We require (and start after) user-1000.slice because that's the user
      # (tpfadmin) that is set for autologin. We also want to make sure the
      # lightdm.service is running.
      After=user-1000.slice lightdm.service
      Requires=user-1000.slice lightdm.service
      
      [Service]
      # This is a forking type process, NOT oneshot NOR simple.
      Type=forking
      # We need to set a DISPLAY or the HVM won't show up on the GUI.
      Environment=DISPLAY=:0
      ExecStart=/bin/qvm-start tpf-keycloak
      # We need to specify a dummy handler for ExecStop, as we handle HVM shutdown in 
      # a systemd user service, so we do not want this service to potentially mess 
      # with that.
      ExecStop=/bin/true
      # We want this service to monitor the HVM and restart it if it crashes or shuts 
      # down.
      Restart=always
      # We need a high value here to ensure the HVM doesn't attempt to restart during 
      # system shutdown.
      RestartSec=120
      # We are monitoring the PID of the following process/file, NOT the status of
      # the qvm-start process itself.
      PIDFile=/var/run/qubes/qubesdb.tpf-keycloak.pid
      
      [Install]
      WantedBy=graphical.target
      ```

  * Create a file named `/usr/lib/systemd/system/tpf-keycloak-hvm-startup.timer` with the following contents:

      ```
      [Unit]
      Description=Start the tpf-keycloak HVM with a timer, ensuring it starts when the GUI has been fully loaded.
      # We require (and start after) user-1000.slice because that's the user
      # (tpfadmin) that is set for autologin.  We also want to make sure the
      # lightdm.service is running.
      After=user-1000.slice lightdm.service
      Requires=user-1000.slice lightdm.service
      
      [Timer]
      # Let's give the GUI 20 seconds to start and settle before we attempt to start
      # our HVM.
      OnActiveSec=20
      # This is the HVM systemd service we want to start.
      Unit=tpf-keycloak-hvm-startup.service
      
      [Install]
      WantedBy=graphical.target
      ```

  * Create a file named `/usr/lib/systemd/user/tpf-keycloak-hvm-shutdown.service` with the following contents:

      ```
      [Unit]
      # This script ensures that the HVM will be stopped at user logout/shutdown, 
      # otherwise the system will hang on shutdown/reboot.
      Description=Stop the tpf-keycloak VM on user logout/system shutdown.
      Before=systemd-exit.service

      [Service]
      # This is a oneshot type of service, as we need it to pay attention to our
      # "Before" requirement in the above "Unit" section.  A simple type of service
      # will not do so.
      Type=oneshot
      # We need a dummy program to run at startup, as we're only actually focused on 
      # shutdown.
      ExecStart=/bin/true
      # In order for the service to "stay running" we need to set "RemainAfterExit".
      RemainAfterExit=yes
      # This is what actually shuts down the HVM.
      ExecStop=/bin/sudo /bin/qvm-shutdown tpf-keycloak --force --wait

      [Install]
      WantedBy=default.target
      ```

  * Then enable these service using this command:
    * ⛔⚠ **_IMPORTANT NOTE!_**  These commands should be executed in the *dom0* terminal when **NOT** in **sudo** nor **su** mode (*i.e., not as root or a user with elevated privileges*)!  This is because the second command needs to run as the *tpfadmin* user itself.

      ```sh
      systemctl enable tpf-keycloak-hvm-startup.timer
      systemctl --user enable tpf-keycloak-hvm-shutdown
      systemctl --user start tpf-keycloak-hvm-shutdown
      ```


[Return to TOC](#toc)


<a name="tpfkc_proxy"/></a>
### Set up proxy VM for access to Keycloak

* Log into the *tpf-proxy* VM and su to the root user.
  * You may need to start the *tpf-proxy* VM if it's not already running.
  * This can be done via SSH via a terminal in *tpf-work*.
* Modify mod_proxy reverse proxy configuration for *Keycloak*.
  * Edit the file */etc/httpd/conf.d/reverse-proxy.conf*.
  * Remove the current contents of the file and replace them with these:

      ```
      ProxyRequests Off
      ProxyPreserveHost On
      SSLProxyEngine On
      SSLProxyVerify none
      SSLProxyCheckPeerCN off
      SSLProxyCheckPeerName off
      ProxyPass /auth/ https://keycloak.tpf.local/auth/
      ProxyPassReverse /auth/ https://keycloak.tpf.local/auth/
      ServerName keycloak.tpf.local
                                                                                
      RequestHeader set X-Forwarded-Proto "https"
                                                                                
      RewriteEngine on
      RewriteCond %{SERVER_NAME} =keycloak.tpf.local
      RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI}[END,QSA,R=permanent]
                                                                                
      RewriteEngine on
      RewriteRule ^(.*) - [E=CLIENT_IP:%{REMOTE_ADDR},L]
      RequestHeader set X-Forwarded-For %{CLIENT_IP}e
      ```

* We need to disable quite a few *ModSecurity* rules to allow for issues with *Keycloak*.
  * ⛔⚠ **_IMPORTANT NOTE!_** If you do not edit these rules you **will** have issues!
  * Edit the file */etc/httpd/conf.d/mod_security2.conf* and add the following at the end of the file:

      ```
      <LocationMatch "/auth/">                                                        
          # modsecurity_crs_20_protocol_violations.conf                               
          SecRuleRemoveById 950109                                                    
          # modsecurity_crs_30_http_policy.conf                                       
          SecRuleRemoveById 960032                                                    
          # modsecurity_crs_40_generic_attacks.conf                                   
          SecRuleRemoveById 960024                                                    
          # modsecurity_crs_41_sql_injection_attacks.conf                             
          SecRuleRemoveById 981231                                                    
          SecRuleRemoveById 981260                                                    
          SecRuleRemoveById 981318                                                    
          SecRuleRemoveById 981172                                                    
          SecRuleRemoveById 981173                                                    
          SecRuleRemoveById 981242                                                    
          SecRuleRemoveById 981243                                                    
          # modsecurity_crs_41_xss_attacks.conf                                       
          SecRuleRemoveById 973334                                                    
          SecRuleRemoveById 973338                                                    
          SecRuleRemoveById 973302                                                    
          SecRuleRemoveById 973347
          # REQUEST-931-APPLICATION-ATTACK-RFI.conf
          SecRuleRemoveById 931100
          # REQUEST-911-METHOD-ENFORCEMENT.conf
          SecRuleRemoveById 911100
          # REQUEST-932-APPLICATION-ATTACK-RCE.conf
          SecRuleRemoveById 932150
      </LocationMatch>                                                                
      ```

* Now restart apache:

    ```sh
    systemctl restart httpd
    ```

* You should now be able to access Keycloak via the proxy server.
  * Open a web browser in the *tpf-work* VM.
    * Test it:
      * Log into the Keycloak admin realm via this URL: `https://proxy/auth/admin/`
      * Log out.
      * Log into the Keycloak *TPF* realm (or whatever you named your realm) via this URL: `https://proxy/auth/admin/TPF-KCVM-KCREALM/console`
      * Don't forget to replace TPF-KCVM-KCREALM with the correct realm name (_this **IS** case sensitive!_).
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is the **_TPF-KCVM-KCREALM_** setting value.
        * ⚠ NOTE!  After logging in you may see a *Forbidden* message within the Keycloak page.  This is OK so long as the Keycloak header appears on top and you have the ability to log out in the upper-right hand corner.
      * Log out.
    * If you did not receive any apache errors then you have been successful and are now able to access Keycloak through the use of Apache and *mod_proxy* / *ModSecurity*! 
 
[Return to TOC](#toc)



<a name="tpfprimary"/></a>
## Create TPF Primary Project VM

The primary project VM (*we will refer to this as just Primary VM from now on*) is the VM where your project, or at least your project's main web interface, will reside.  Your project will only be reachable through the proxy.

[Return to TOC](#toc)


<a name="tpfprimary_clone"/></a>
### Clone stock CentOS HVM to new TPF Primary VM

* From a terminal in *Dom0*:
  * Clone the new HVM named *tpf-primary* from *tpf-stock_centos_7*

      ```sh
      qvm-clone tpf-stock_centos_7 tpf-primary
      ```

  * Set the HVM's firewall to *tpf-firewall* and set the HVM label.

      ```sh
      qvm-prefs -s tpf-primary netvm tpf-firewall
      qvm-prefs -s tpf-primary label gray
      ```

  * Get the IP address for the new VM:

      ```sh
      qvm-ls -n tpf-primary
      ```

    * The IP address is in the *ip* column
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-PRIMARYVM-IP_** setting value.
  * Start the HVM manually (unless you are going to reboot)

      ```sh
      qvm-start tpf-primary
      ```

[Return to TOC](#toc)


<a name="tpfprimary_net"/></a>
### Configure networking / hostname / hosts

* From within the HVM, log in as the *root* user and perform the following operations.
  * Change the user passwords
    * Because we just cloned the *stock CentOS 7 HVM*, The *root* and *tpf* user passwords are the same as those used in that HVM (*stock CentOS 7 HVM*).
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), these are the values for the **_TPF-STOCKVM-ROOTPASS_** and **_TPF-STOCKVM-TPFPASS_** settings.
    * Change these passwords:
      * `passwd root`
        * ⛔⚠ **_IMPORTANT NOTE!_ DO NOT USE THE SAME PASSWORDS!  Each and every VM password should be unique.  Use established best practices here.**
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-PRIMARYVM-ROOTPASS_** setting value.
      * `passwd tpf`
        * ⛔⚠ **_IMPORTANT NOTE!_ DO NOT USE THE SAME PASSWORDS!  Each and every VM password should be unique.  Use established best practices here.**
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-PRIMARYVM-TPFPASS_** setting value.
  * Change the hostname
    * Run the `nmtui` command.  Choose the option to *Set system hostname*.
      * Set the hostname to *primary.tpf.local*
  * Change the IP address
    * Run the `nmtui` command again.  Choose the option to *Edit a connection*. 
      * Choose the connection *eth0* and then *Edit...*.
      * Change the IP address to the address we found above.  
        * In *IPv4 CONFIGURATION* in *Addresses*
          * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), use the value for the **_TPF-PRIMARYVM-IP_** setting.
          * ⚠ *Ensure to append `/32` to the end of the IP Address!*
            * ⛔ NOT `/24`, otherwise Qubes networking will have issues!
        * The other information should remain the same.
  * Update the */etc/hosts* file
    * Edit the */etc/hosts* file
      * Change the line for *stock.tpf.local*
        * Change the hostname from *stock* to *primary* (should be done twice on that line, for each instance of the hostname *stock*).
        * Change the IP address to what we just set up.
      * Also add a new line for *proxy.tpf.local*
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), use the value for the **_TPF-PROXYVM-IP_** setting.

          ```
          TPF-PROXYVM-IP  proxy.tpf.local proxy
          ```

      * Also add a new line for *keycloak.tpf.local*
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), use the value for the **_TPF-KCVM-IP_** setting.

          ```
          TPF-KCVM-IP  keycloak.tpf.local keycloak
          ```

* Now reboot the Primary HVM.  
  * ⚠ Qubes doesn't actually allow VMs to be automatically rebooted, so just shut it down, then you'll have to start it again manually.

[Return to TOC](#toc)


<a name="tpfprimary_worknet"/></a>
### Enable networking between *tpf-primary*, *tpf-work*, *tpf-proxy* and *tpf-keycloak*.

Just like we did previously with *tpf-stock_centos_7* we're going to enable *tpf-work*, *tpf-proxy*, and *tpf-keycloak* to talk to *tpf-primary*.

* Start a new terminal in *tpf-firewall*.
* Edit the file */rw/config/qubes-firewall-user-script*
  * Add the following rules:
    * Don't forget to replace the values for **TPF-WORKVM-IP**, **TPF-PROXYVM-IP**, **TPF-KCVM-IP**, and **TPF-PRIMARYVM-IP** below!
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), these are the **_TPF-WORKVM-IP_**, **TPF-PROXYVM-IP**, **TPF-KCVM-IP** AND **TPF-PRIMARYVM-IP** setting values.

        ```sh
        # Allow tpf-work and tpf-primary to talk to each other.
        iptables -I FORWARD 2 -s TPF-WORKVM-IP -d TPF-PRIMARYVM-IP -j ACCEPT
        iptables -I FORWARD 2 -s TPF-PRIMARYVM-IP -d TPF-WORKVM-IP -j ACCEPT
        # Allow tpf-proxy and tpf-primary to talk to each other.
        iptables -I FORWARD 2 -s TPF-PROXYVM-IP -d TPF-PRIMARYVM-IP -j ACCEPT
        iptables -I FORWARD 2 -s TPF-PRIMARYVM-IP -d TPF-PROXYVM-IP -j ACCEPT
        # Allow tpf-keycloak and tpf-primary to talk to each other.
        iptables -I FORWARD 2 -s TPF-KCVM-IP -d TPF-PRIMARYVM-IP -j ACCEPT
        iptables -I FORWARD 2 -s TPF-PRIMARYVM-IP -d TPF-KCVM-IP -j ACCEPT
        ```

* Now run the */rw/config/qubes-firewall-user-script* script to enable the rules right now for the current session, as this file only runs on bootup.

    ```sh
    sudo /rw/config/qubes-firewall-user-script
    ```

* The *tpf-work* VM and *tpf-keycloak*, *tpf-proxy*, and *tpf-primary* HVMs should now to be able to talk to each other.
* Next we want to add a hostname entry in */etc/hosts* on *tpf-work* for *tpf-primary*.
  * From a terminal in *tpf-work* edit the */etc/hosts* file.
    * Add a line like the following:
      * Don't forget to replace the value for **TPF-PRIMARYVM-IP** below!
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is the **_TPF-PRIMARYVM-IP_** setting value.

        ```
        TPF-PRIMARYVM-IP  primary.tpf.local primary
        ```

* Now we need to do the same thing in */etc/hosts* on *tpf-proxy* for *tpf-primary*.
  * From a terminal in *tpf-proxy* edit the */etc/hosts* file.
    * Add a line like the following:
      * Don't forget to replace the value for **TPF-PRIMARYVM-IP** below!
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is the **_TPF-PRIMARYVM-IP_** setting value.

        ```
        TPF-PRIMARYVM-IP  primary.tpf.local primary
        ```

* Now we need to do the same thing in */etc/hosts* on *tpf-keycloak* for *tpf-primary*.
  * From a terminal in *tpf-keycloak* edit the */etc/hosts* file.
    * Add a line like the following:
      * Don't forget to replace the value for **TPF-PRIMARYVM-IP** below!
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is the **_TPF-PRIMARYVM-IP_** setting value.

        ```
        TPF-PRIMARYVM-IP  primary.tpf.local primary
        ```

[Return to TOC](#toc)


<a name="tpfprimary_autostart"/></a>
### Enable VM autostart on boot and crash

Because this VM is custom we need a custom way to have it automatically start on boot, restart automatically on failure/crash, and shutdown properly.  We can achieve this via *systemd*.  

Unfortunately, for several reasons related to how services/sessions in Qubes work, we need to create separate systemd service files for startup and shutdown in order to ensure reliable operation.  In particular we need to create a systemd timer to ensure the HVM does not start until the GUI is fully up and running.

* In a terminal in *dom0*:
  * Create a file named `/usr/lib/systemd/system/tpf-primary-hvm-startup.service` with the following contents:

      ```
      [Unit]
      Description=Start the tpf-primary HVM, restart on HVM crash/shutdown.
      # We require (and start after) user-1000.slice because that's the user
      # (tpfadmin) that is set for autologin. We also want to make sure the
      # lightdm.service is running.
      After=user-1000.slice lightdm.service
      Requires=user-1000.slice lightdm.service
      
      [Service]
      # This is a forking type process, NOT oneshot NOR simple.
      Type=forking
      # We need to set a DISPLAY or the HVM won't show up on the GUI.
      Environment=DISPLAY=:0
      ExecStart=/bin/qvm-start tpf-primary
      # We need to specify a dummy handler for ExecStop, as we handle HVM shutdown in 
      # a systemd user service, so we do not want this service to potentially mess 
      # with that.
      ExecStop=/bin/true
      # We want this service to monitor the HVM and restart it if it crashes or shuts 
      # down.
      Restart=always
      # We need a high value here to ensure the HVM doesn't attempt to restart during 
      # system shutdown.
      RestartSec=120
      # We are monitoring the PID of the following process/file, NOT the status of
      # the qvm-start process itself.
      PIDFile=/var/run/qubes/qubesdb.tpf-primary.pid
      
      [Install]
      WantedBy=graphical.target
      ```

  * Create a file named `/usr/lib/systemd/system/tpf-primary-hvm-startup.timer` with the following contents:

      ```
      [Unit]
      Description=Start the tpf-primary HVM with a timer, ensuring it starts when the GUI has been fully loaded.
      # We require (and start after) user-1000.slice because that's the user
      # (tpfadmin) that is set for autologin.  We also want to make sure the
      # lightdm.service is running.
      After=user-1000.slice lightdm.service
      Requires=user-1000.slice lightdm.service
      
      [Timer]
      # Let's give the GUI 20 seconds to start and settle before we attempt to start
      # our HVM.
      OnActiveSec=20
      # This is the HVM systemd service we want to start.
      Unit=tpf-primary-hvm-startup.service
      
      [Install]
      WantedBy=graphical.target
      ```

  * Create a file named `/usr/lib/systemd/user/tpf-primary-hvm-shutdown.service` with the following contents:

      ```
      [Unit]
      # This script ensures that the HVM will be stopped at user logout/shutdown, 
      # otherwise the system will hang on shutdown/reboot.
      Description=Stop the tpf-primary VM on user logout/system shutdown.
      Before=systemd-exit.service

      [Service]
      # This is a oneshot type of service, as we need it to pay attention to our
      # "Before" requirement in the above "Unit" section.  A simple type of service
      # will not do so.
      Type=oneshot
      # We need a dummy program to run at startup, as we're only actually focused on 
      # shutdown.
      ExecStart=/bin/true
      # In order for the service to "stay running" we need to set "RemainAfterExit".
      RemainAfterExit=yes
      # This is what actually shuts down the HVM.
      ExecStop=/bin/sudo /bin/qvm-shutdown tpf-primary --force --wait

      [Install]
      WantedBy=default.target
      ```

  * Then enable these service using this command:
    * ⛔⚠ **_IMPORTANT NOTE!_**  These commands should be executed in the *dom0* terminal when **NOT** in **sudo** nor **su** mode (*i.e., not as root or a user with elevated privileges*)!  This is because the second command needs to run as the *tpfadmin* user itself.

      ```sh
      systemctl enable tpf-primary-hvm-startup.timer
      systemctl --user enable tpf-primary-hvm-shutdown
      systemctl --user start tpf-primary-hvm-shutdown
      ```

[Return to TOC](#toc)

