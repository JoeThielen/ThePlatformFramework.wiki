These are part **2** of **3** of the detailed steps required to set up a track2 install.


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
* [Create test web app](#tpftestapp)
  * [Install Apache & PHP](#tpftestapp_rpms)
  * [Configure proxy to access test web app](#tpftestapp_proxy)
  * [Create a new client in Keycloak for our test web app](#tpftestapp_kcclient)
* [Create TPF Admin VM](#tpfadmin)
  * [Clone stock CentOS HVM to new admin VM](#tpfadmin_clone)
  * [Configure networking / hostname / hosts](#tpfadmin_net)
  * [Enable networking between *tpf-admin*, *tpf-primary*, *tpf-work*, *tpf-proxy*, and *tpf-keycloak*](#tpfadmin_worknet)
  * [Enable VM autostart on boot and crash](#tpfadmin_autostart)
* [Configure networking / port forwarding from outside world](#tpfworldnet)
  * [What can I access remotely?](#tpfworldaccess)
* [Create TPF DB VM](#tpfdb)
  * [Clone stock CentOS HVM to new DB VM](#tpfdb_clone)
  * [Configure networking / hostname / hosts](#tpfdb_net)
  * [Enable networking between *tpf-db*, *tpf-admin*, *tpf-primary*, and *tpf-work*](#tpfdb_worknet)
  * [Enable VM autostart on boot and crash](#tpfdb_autostart)
  * [Setup MySQL](#tpfdb_mysql)
  * [Setup Neo4j](#tpfdb_neo4j)
  * [Increase *tpf-firewall* network connections](#tpfdb_conntrack)
* [Set up Single Packet Authorization (SPA) on tpf-admin](#tpfadminspa)
* [Set up simple remote management of basic Qubes functions](#tpfqubesremote)
  * [*tpf-firewall* prerequisite work](#tpfqubesremote_prereq)
  * [Create *TPFCmd* user and script on *tpf-admin*](#tpfqubesremote_adminscript)
  * [Enable *tpf-firewall* SSH access to *tpf-admin*](#tpfqubesremote_ssh)
  * [Create script on *tpf-firewall*](#tpfqubesremote_firewallscript)
  * [Create script on *dom0*](#tpfqubesremote_dom0script)
  * [Test it!](#tpfqubesremote_testit)


<a name="tpftestapp"/></a>
## Create test web app

Now, finally, we're might get to do something fun.  We're going to tie everything together and create a sample app on our primary VM which ties into Keycloak and can be accessed via the proxy.  

[Return to TOC](#toc)


<a name="tpftestapp_rpms"/></a>
### Install Apache & PHP

  * Open a terminal in the *tpf-primary* VM.
  * Make sure the system is updated

      ```sh
      yum -y update
      ```

  * Make sure Apache is installed and enabled on 443 (HTTPS)

      ```sh
      yum -y install httpd mod_ssl
      systemctl start httpd
      systemctl enable httpd
      firewall-cmd --add-service https
      firewall-cmd --add-service https --permanent
      ```

  * Install PHP7.1 for CentOS 7
    * This requires the addition of the [*IUS* Repo](https://www.iuscommunity.org)

      ```sh
      yum -y install https://centos7.iuscommunity.org/ius-release.rpm
      yum -y install php71u php71u-cli php71u-json php71u-devel php71u-xml pear1u libuuid-devel gcc
      ```

  * Install the PECL UUID PHP extension
    * This is for the ability to create UUIDs

      ```sh
      yes '' | pecl install uuid
      echo "; Enable uuid extension module" > /etc/php.d/40-uuid.ini
      echo "extension = uuid.so" >> /etc/php.d/40-uuid.ini
      ```

  * Restart the Apache web server.

      ```sh
      systemctl restart httpd
      ```

[Return to TOC](#toc)


<a name="tpftestapp_proxy"/></a>
### Configure proxy to access test web app

* Let's create a simple *Hello World* PHP app on *tpf-primary*.
  * Create a new directory named */var/www/html/testapp*

      ```sh
      mkdir /var/www/html/testapp
      ```

  * Now create a PHP script named */var/www/html/testapp/index.php* and add the following contents:

      ```php
      <?php

      echo "Hello world!";
      ```

* Now open a web browser in the *tpf-work* VM and make sure our test PHP app works when accessed directly on the *tpf-primary* VM...
  * Use this URL:  `https://primary/testapp/index.php`
  * You should see `Hello world!` on the screen.
    * ⛔ **If this does NOT work, you MUST fix the issue before continuing!**
* Next we want to modify the proxy to enable access to the test web app.
  * Open a terminal in the *tpf-proxy* VM.
  * Edit the file */etc/httpd/conf.d/reverse-proxy.conf*
    * Find these lines:

        ```
        ProxyPass /auth/ https://keycloak.tpf.local/auth/                
        ProxyPassReverse /auth/ https://keycloak.tpf.local/auth/         
        ```

    * Add these lines below the above lines.

        ```
        ProxyPass /testapp https://primary.tpf.local/testapp              
        ProxyPassReverse /testapp https://primary.tpf.local/testapp       
        ```

  * Restart Apache.

      ```sh
      systemctl restart httpd
      ```

* Go back to the web browser in the *tpf-work* VM and make sure our test PHP app works when accessed via the proxy...
  * Use this URL:  `https://proxy/testapp`
  * You should see `Hello world!` on the screen.
    * ⛔ **If this does NOT work, you MUST fix the issue before continuing!**
* Now we need to disable some ModSecurity rules for our new test app.
  * Edit */etc/httpd/conf.d/mod_security2.conf*
  * At the bottom of the file add this code:

      ```
      <LocationMatch "/testapp*">
          # modsecurity_crs_41_sql_injection_attacks.conf
          SecRuleRemoveById 981173
      </LocationMatch>
      ```

  * Restart Apache.

      ```sh
      systemctl restart httpd
      ```


[Return to TOC](#toc)


<a name="tpftestapp_kcclient"/></a>
### Create a new client in Keycloak for our test web app

* Now open a web browser in the *tpf-work* VM.
  * Go to the Keycloak admin login via the proxy VM and log in as the *admin* user.
    * Use this URL: `https://proxy/auth/admin/`
  * On the left-hand side under *Configure*, click on *Clients*.
  * Click on the *Create* button in the upper-right hand corner.
  * In the *Client ID* field, enter `testapp`. and click the *Save* button.
  * In the drop-down box for *Access Type*, choose `confidential`.
  * In the *Valid Redirect URIs* field, enter `https://proxy/testapp` then press the *+* button to the right.
  * Add three more for:
    * `https://proxy/testapp/`
      * *Note that this one has an extra forward slash at the end!!!*
    * For the below two, ensure to replace *QUBES-EXTIP* below with the appropriate value for the machine's external IP address.
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is the **_QUBES-EXTIP_** setting value.
    * `https://QUBES-EXTIP/testapp`
    * `https://QUBES-EXTIP/testapp/`
      * *Note that this one has an extra forward slash at the end!!!*
  * Click the *Save* button at the bottom.
  * Click the *Installation* tab.
  * For *Format Option* select *Keycloak OIDC JSON*.
  * We will need this information below, keep this window open.
* Next we need to create our app.
  * Open a terminal to the *tpf-primary* VM.
  * We need the *php-jwt* package.
  
      ```sh
      cd /var/www/html/testapp
      wget https://github.com/firebase/php-jwt/archive/master.zip
      unzip master.zip
      mv php-jwt-master/src/* .
      ```

  * Retrieve the TPF testapp gist...

      ```sh
      wget https://gist.github.com/JoeThielen/21f53cd07264cff4b7bec826d6fa257d/raw/3ab1ee1f404c64cff58019a4fe14851c7252de1f/TPF-testapp-index.php --output-document=index.php
      ```

  * Edit the testapp *index.php* file
    * Near the top of the file is a variable named `$tpf_settings_json`, copy and paste the contents of the *Keycloak OIDC JSON* from the window we left open into this variable, between the two single quotes.
    * Directly below that is a variable named `$tpf_host_public`.  Change **QUBES-EXTIP** to the correct value.
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is the **_QUBES-EXTIP_** setting value.

* The test app is now ready to use.  However, due to the way TPF is set up, you can not access the app via keycloak from within the TPF system itself.  We must now set up access from the outside world, then we can use another computer and access our test app!  Before we can do that however, we want to set up another VM, one which we can use via SSH from the outside world as well.

[Return to TOC](#toc)


<a name="tpfadmin"/></a>
## Create TPF Admin VM

The TPF Admin VM provides administrative functions, as well as remote SSH access to the TPF system.

[Return to TOC](#toc)


<a name="tpfadmin_clone"/></a>
### Clone stock CentOS HVM to new TPF Admin VM

* From a terminal in *Dom0*:
  * Clone the new HVM named *tpf-admin* from *tpf-stock_centos_7*

      ```sh
      qvm-clone tpf-stock_centos_7 tpf-admin
      ```

  * Set the HVM's firewall to *tpf-firewall* and set the HVM label.

      ```sh
      qvm-prefs -s tpf-admin netvm tpf-firewall
      qvm-prefs -s tpf-admin label gray
      ```

  * Get the IP address for the new VM:

      ```sh
      qvm-ls -n tpf-admin
      ```

    * The IP address is in the *ip* column
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-ADMINVM-IP_** setting value.
  * Start the HVM manually (unless you are going to reboot)

      ```sh
      qvm-start tpf-admin
      ```

[Return to TOC](#toc)


<a name="tpfadmin_net"/></a>
### Configure networking / hostname / hosts

* From within the HVM, log in as the *root* user and perform the following operations.
  * Change the user passwords
    * Because we just cloned the *stock CentOS 7 HVM*, The *root* and *tpf* user passwords are the same as those used in that HVM (*stock CentOS 7 HVM*).
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), these are the values for the **_TPF-STOCKVM-ROOTPASS_** and **_TPF-STOCKVM-TPFPASS_** settings.
    * Change these passwords:
      * `passwd root`
        * ⛔⚠ **_IMPORTANT NOTE!_ DO NOT USE THE SAME PASSWORDS!  Each and every VM password should be unique.  Use established best practices here.**
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-ADMINVM-ROOTPASS_** setting value.
      * `passwd tpf`
        * ⛔⚠ **_IMPORTANT NOTE!_ DO NOT USE THE SAME PASSWORDS!  Each and every VM password should be unique.  Use established best practices here.**
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-ADMINVM-TPFPASS_** setting value.
  * Change the hostname
    * Run the `nmtui` command.  Choose the option to *Set system hostname*.
      * Set the hostname to *admin.tpf.local*
  * Change the IP address
    * Run the `nmtui` command again.  Choose the option to *Edit a connection*. 
      * Choose the connection *eth0* and then *Edit...*.
      * Change the IP address to the address we found above.  
        * In *IPv4 CONFIGURATION* in *Addresses*
          * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), use the value for the **_TPF-ADMINVM-IP_** setting.
          * ⚠ *Ensure to append `/32` to the end of the IP Address!*
            * ⛔ NOT `/24`, otherwise Qubes networking will have issues!
        * The other information should remain the same.
  * Update the */etc/hosts* file
    * Edit the */etc/hosts* file
      * Change the line for *stock.tpf.local*
        * Change the hostname from *stock* to *admin* (should be done twice on that line, for each instance of the hostname *stock*).
        * Change the IP address to what we just set up.
      * Also add a new line for the following HVMs:
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), use the referenced values.

          ```
          TPF-PROXYVM-IP  proxy.tpf.local proxy
          TPF-KCVM-IP  keycloak.tpf.local keycloak
          TPF-PRIMARYVM-IP  primary.tpf.local primary
          ```

* Now reboot the Admin HVM.  
  * ⚠ Qubes doesn't actually allow VMs to be automatically rebooted, so just shut it down, then you'll have to start it again manually.

[Return to TOC](#toc)


<a name="tpfadmin_worknet"/></a>
### Enable networking between *tpf-admin*, *tpf-primary*, *tpf-work*, *tpf-proxy* and *tpf-keycloak*.

Just like we did previously with *tpf-stock_centos_7* we're going to enable *tpf-work*, *tpf-proxy*, *tpf-keycloak*, and *tpf-primary* to talk to *tpf-admin*.

* Start a new terminal in *tpf-firewall*.
* Edit the file */rw/config/qubes-firewall-user-script*
  * Add the following rules:
    * Don't forget to replace the values for **TPF-WORKVM-IP**, **TPF-PROXYVM-IP**, **TPF-KCVM-IP**, **TPF-PRIMARYVM-IP**, and **TPF-ADMINVM-IP** below!
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), use the referenced values.

        ```sh
        # Allow tpf-work and tpf-admin to talk to each other.
        iptables -I FORWARD 2 -s TPF-WORKVM-IP -d TPF-ADMINVM-IP -j ACCEPT
        iptables -I FORWARD 2 -s TPF-ADMINVM-IP -d TPF-WORKVM-IP -j ACCEPT
        # Allow tpf-proxy and tpf-admin to talk to each other.
        iptables -I FORWARD 2 -s TPF-PROXYVM-IP -d TPF-ADMINVM-IP -j ACCEPT
        iptables -I FORWARD 2 -s TPF-ADMINVM-IP -d TPF-PROXYVM-IP -j ACCEPT
        # Allow tpf-keycloak and tpf-admin to talk to each other.
        iptables -I FORWARD 2 -s TPF-KCVM-IP -d TPF-ADMINVM-IP -j ACCEPT
        iptables -I FORWARD 2 -s TPF-ADMINVM-IP -d TPF-KCVM-IP -j ACCEPT
        # Allow tpf-primary and tpf-admin to talk to each other.
        iptables -I FORWARD 2 -s TPF-PRIMARYVM-IP -d TPF-ADMINVM-IP -j ACCEPT
        iptables -I FORWARD 2 -s TPF-ADMINVM-IP -d TPF-PRIMARYVM-IP -j ACCEPT
        ```

* Now run the */rw/config/qubes-firewall-user-script* script to enable the rules right now for the current session, as this file only runs on bootup.

    ```sh
    sudo /rw/config/qubes-firewall-user-script
    ```

* The *tpf-work* VM and *tpf-keycloak*, *tpf-proxy*, *tpf-primary*, and *tpf-admin* HVMs should now to be able to talk to each other.
* Next we want to add a hostname entry in */etc/hosts* on *tpf-work*, *tpf-proxy*, *tpf-keycloak*, and *tpf-proxy* for *tpf-admin*.
  * Repeat the following directions on each of the above mentioned HVMs (except *tpf-admin* itself):
  * From a terminal in the appropriate HVM edit the */etc/hosts* file.
    * Add a line like the following:
      * Don't forget to replace the value for **TPF-ADMINVM-IP** below!
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is the **_TPF-ADMINVM-IP_** setting value.

        ```
        TPF-ADMINVM-IP  admin.tpf.local admin
        ```

[Return to TOC](#toc)


<a name="tpfadmin_autostart"/></a>
### Enable VM autostart on boot and crash

Because this VM is custom we need a custom way to have it automatically start on boot, restart automatically on failure/crash, and shutdown properly.  We can achieve this via *systemd*.  

Unfortunately, for several reasons related to how services/sessions in Qubes work, we need to create separate systemd service files for startup and shutdown in order to ensure reliable operation.  In particular we need to create a systemd timer to ensure the HVM does not start until the GUI is fully up and running.

* In a terminal in *dom0*:
  * Create a file named `/usr/lib/systemd/system/tpf-admin-hvm-startup.service` with the following contents:

      ```
      [Unit]
      Description=Start the tpf-admin HVM, restart on HVM crash/shutdown.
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
      ExecStart=/bin/qvm-start tpf-admin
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
      PIDFile=/var/run/qubes/qubesdb.tpf-admin.pid
      
      [Install]
      WantedBy=graphical.target
      ```

  * Create a file named `/usr/lib/systemd/system/tpf-admin-hvm-startup.timer` with the following contents:

      ```
      [Unit]
      Description=Start the tpf-admin HVM with a timer, ensuring it starts when the GUI has been fully loaded.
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
      Unit=tpf-admin-hvm-startup.service
      
      [Install]
      WantedBy=graphical.target
      ```

  * Create a file named `/usr/lib/systemd/user/tpf-admin-hvm-shutdown.service` with the following contents:

      ```
      [Unit]
      # This script ensures that the HVM will be stopped at user logout/shutdown, 
      # otherwise the system will hang on shutdown/reboot.
      Description=Stop the tpf-admin VM on user logout/system shutdown.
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
      ExecStop=/bin/sudo /bin/qvm-shutdown tpf-admin --force --wait

      [Install]
      WantedBy=default.target
      ```

  * Then enable these service using this command:
    * ⛔⚠ **_IMPORTANT NOTE!_**  These commands should be executed in the *dom0* terminal when **NOT** in **sudo** nor **su** mode (*i.e., not as root or a user with elevated privileges*)!  This is because the second command needs to run as the *tpfadmin* user itself.

      ```sh
      systemctl enable tpf-admin-hvm-startup.timer
      systemctl --user enable tpf-admin-hvm-shutdown
      systemctl --user start tpf-admin-hvm-shutdown
      ```

[Return to TOC](#toc)



<a name="tpfworldnet"/></a>
## Configure networking / port forwarding from outside world

The whole point of all this is to be able to access our app from the outside world.  In order to do that we need to do two things:
* Enable the outside world access into the Qubes system via the *sys-net* VM and forward that traffic to *tpf-firewall*.
* On the *tpf-firewall* VM, take that traffic and forward it to *tpf-proxy*.

Additionally, we'd like to gain access to SSH to the *tpf-admin* VM for administrative / maintenance tasks remotely.  This involves the same items as above, except in *tpf-firewall* we want SSH traffic to forward to *tpf-admin*.

Follow this process:

* Start a terminal in the *sys-net* VM.
* Become root:

    ```sh
    sudo su
    ```

* Make the */rw/config/qubes-firewall-user-script* and */rw/config/rc.local* scripts executable.

    ```sh
    chmod a+x /rw/config/qubes-firewall-user-script /rw/config/rc.local
    ```

* Set up */rw/config/rc.local* script to run the */rw/config/qubes-firewall-user-script* on bootup.
  * Edit the file */rw/config/rc.local*
  * Add the following line:

      ```sh
      sudo /rw/config/qubes-firewall-user-script
      ```

* Edit */rw/config/qubes-firewall-user-script* and add the following contents.
  * ⚠ **_IMPORTANT NOTE!_** There are quite a few variables in the below script.  Anything that starts with *TPF-* or *QUBES-*. Be sure to replace them with the appropriate values!
  * ⛔ **EXCEPT TPF-PORTS**, that is simply the name of our firewall rule, leave that as is. 
  * 📝 The [track2 settings cheat sheet](track2-settings_cheat_sheet) is your friend here!

    ```sh
    # Allow HTTPS/443 and SSH/22 to be forwarded from outside world to tpf-firewall.
    # tpf-firewall will then forward these ports to their appropriate destination VM.
    iptables -t nat -N TPF-PORTS
    iptables -t nat -A TPF-PORTS -j DNAT --to-destination TPF-FIREWALLVM-IP
    iptables -t nat -A PREROUTING -i QUBES-SYSNET-IFNAME -p tcp --dport 443 -d QUBES-EXTIP -j TPF-PORTS
    iptables -t nat -A PREROUTING -i QUBES-SYSNET-IFNAME -p tcp --dport 22 -d QUBES-EXTIP -j TPF-PORTS
    iptables -N TPF-PORTS
    iptables -A TPF-PORTS -j ACCEPT
    iptables -I FORWARD 2 -d TPF-FIREWALLVM-IP -p tcp --dport 443 -m conntrack --ctstate NEW -j TPF-PORTS
    iptables -I FORWARD 2 -d TPF-FIREWALLVM-IP -p tcp --dport 22 -m conntrack --ctstate NEW -j TPF-PORTS
    ```

* Start a terminal in the *tpf-firewall* VM.
* Become root:

    ```sh
    sudo su
    ```

* Edit */rw/config/qubes-firewall-user-script*
  * Add the following contents at the bottom of the file.
    * ⚠ **_IMPORTANT NOTE!_** There are quite a few variables in the below script.  Anything that starts with *TPF-*. Be sure to replace them with the appropriate values!
    * ⛔ **EXCEPT TPF-HTTPS AND TPF-SSH**, those are simply the names of our firewall rules, leave those as is. 
    * 📝 The [track2 settings cheat sheet](track2-settings_cheat_sheet) is your friend here!

      ```sh
      # Allow HTTPS/443 to be forwarded from sys-net to tpf-proxy.
      iptables -t nat -N TPF-HTTPS
      iptables -t nat -A TPF-HTTPS -j DNAT --to-destination TPF-PROXYVM-IP
      iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 443 -d TPF-FIREWALLVM-IP -j TPF-HTTPS
      iptables -N TPF-HTTPS
      iptables -A TPF-HTTPS -j ACCEPT
      iptables -I FORWARD 4 -d TPF-PROXYVM-IP -p tcp --dport 443 -m conntrack --ctstate NEW -j TPF-HTTPS

      # Allow SSH/22 to be forwarded from sys-net to tpf-admin.
      iptables -t nat -N TPF-SSH
      iptables -t nat -A TPF-SSH -j DNAT --to-destination TPF-ADMIN-IP
      iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 22 -d TPF-FIREWALLVM-IP -j TPF-SSH
      iptables -N TPF-SSH
      iptables -A TPF-SSH -j ACCEPT
      iptables -I FORWARD 4 -d TPF-ADMIN-IP -p tcp --dport 22 -m conntrack --ctstate NEW -j TPF-SSH
      ```

* ⟳ Now reboot the system.  You may or may not be able to get these rules running without a reboot, but it'll be much cleaner to perform a full reboot.
  * If all worked, you should be able to access the following URL from another computer on the network, i.e., *not a Qubes VM*!
    * Ensure to replace *QUBES-EXTIP* below with the appropriate value for the machine's external IP address.
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is the **_QUBES-EXTIP_** setting value.

    * `https://QUBES-EXTIP/testapp/`

[Return to TOC](#toc)


<a name="tpfworldaccess"/></a>
### What can I access remotely?

* **HTTPS**
  * You can now access anything available via *tpf-proxy* via HTTPS.  
    * For example, you can use your web browser to access the test app!
      * `https://QUBES-EXTIP/testapp`
* **SSH**
  * You can now access the *tpf-admin* VM via SSH on port 22 via `QUBES-EXTIP`.
    * After SSHing into *tpf-admin* you can then SSH again into one of the other TPF VMs:
      * *tpf-proxy*
      * *tpf-keycloak*
      * *tpf-primary*
      * *tpf-db*
    * ✹ **_PERSONAL PREFERENCE_** - If you intend on using GUI programs on the different VMs, you may wish to enable automatic X11 forwarding:
      * On *tpf-admin*, edit `/etc/ssh/ssh_config` and change this line:
        * `#   ForwardX11 no`
      * To:
        * `    ForwardX11 yes`
    * You can even install Firefox, and run it remotely over SSH!
      * ✹ **_PERSONAL PREFERENCE_** - If you have an issue with newer versions of Firefox, you may wish to revert to version 49, it is known to work fairly well.
        * Specifically:  [RPMFind Firefox 45.4.0-1.el7 x86_64](ftp://rpmfind.net/linux/centos/7.3.1611/os/x86_64/Packages/firefox-45.4.0-1.el7.centos.x86_64.rpm)
        * If you install this version, you may wish to stop the *yum package manager* from trying to update it.
          * Edit */etc/yum.conf*
             * In the `[main]` section, see if there is a line for `exclude=`.  If not, create one.
             * Add `firefox*` to the `exclude=` line.
               * Like this:
                 * `exclude=firefox*`
             * *yum* will no longer pay attention to *firefox* packages.  
             * This may be an issue if you want to install a different one.  To do so you must use the *rpm* command to directly install it!

[Return to TOC](#toc)


<a name="tpfdb"/></a>
## Create TPF DB VM

⚠ **_IMPORTANT NOTE!_**  If you do not wish to place your DB services in a separate VM, then all steps related to *tpf-db* are **optional**!!

The TPF DB VM provides database services to *tpf-primary*.  For TPF, we're going to set up *MySQL* (for RDBMS) and *Neo4j* (for graphs).

[Return to TOC](#toc)


<a name="tpfdb_clone"/></a>
### Clone stock CentOS HVM to new TPF DB VM

* From a terminal in *Dom0*:
  * Clone the new HVM named *tpf-db* from *tpf-stock_centos_7*

      ```sh
      qvm-clone tpf-stock_centos_7 tpf-db
      ```

  * Set the HVM's firewall to *tpf-firewall* and set the HVM label.

      ```sh
      qvm-prefs -s tpf-db netvm tpf-firewall
      qvm-prefs -s tpf-db label gray
      ```

  * Get the IP address for the new VM:

      ```sh
      qvm-ls -n tpf-db
      ```

    * The IP address is in the *ip* column
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-DBVM-IP_** setting value.
  * Start the HVM manually (unless you are going to reboot)

      ```sh
      qvm-start tpf-db
      ```

[Return to TOC](#toc)


<a name="tpfdb_net"/></a>
### Configure networking / hostname / hosts

* From within the HVM, log in as the *root* user and perform the following operations.
  * Change the user passwords
    * Because we just cloned the *stock CentOS 7 HVM*, The *root* and *tpf* user passwords are the same as those used in that HVM (*stock CentOS 7 HVM*).
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), these are the values for the **_TPF-STOCKVM-ROOTPASS_** and **_TPF-STOCKVM-TPFPASS_** settings.
    * Change these passwords:
      * `passwd root`
        * ⛔⚠ **_IMPORTANT NOTE!_ DO NOT USE THE SAME PASSWORDS!  Each and every VM password should be unique.  Use established best practices here.**
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-DBVM-ROOTPASS_** setting value.
      * `passwd tpf`
        * ⛔⚠ **_IMPORTANT NOTE!_ DO NOT USE THE SAME PASSWORDS!  Each and every VM password should be unique.  Use established best practices here.**
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-DBVM-TPFPASS_** setting value.
  * Change the hostname
    * Run the `nmtui` command.  Choose the option to *Set system hostname*.
      * Set the hostname to *db.tpf.local*
  * Change the IP address
    * Run the `nmtui` command again.  Choose the option to *Edit a connection*. 
      * Choose the connection *eth0* and then *Edit...*.
      * Change the IP address to the address we found above.  
        * In *IPv4 CONFIGURATION* in *Addresses*
          * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), use the value for the **_TPF-DBVM-IP_** setting.
          * ⚠ *Ensure to append `/32` to the end of the IP Address!*
            * ⛔ NOT `/24`, otherwise Qubes networking will have issues!
        * The other information should remain the same.
  * Update the */etc/hosts* file
    * Edit the */etc/hosts* file
      * Change the line for *stock.tpf.local*
        * Change the hostname from *stock* to *db* (should be done twice on that line, for each instance of the hostname *stock*).
        * Change the IP address to what we just set up.
      * Also add a new line for the following HVMs:
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), use the referenced values.

          ```
          TPF-PRIMARYVM-IP  primary.tpf.local primary
          TPF-ADMINVM-IP  admin.tpf.local primary
          ```

* Now reboot the DB HVM.  
  * ⚠ Qubes doesn't actually allow VMs to be automatically rebooted, so just shut it down, then you'll have to start it again manually.

[Return to TOC](#toc)


<a name="tpfdb_worknet"/></a>
### Enable networking between *tpf-db*, *tpf-admin*, *tpf-primary*, and *tpf-work*.

Just like we did previously with *tpf-stock_centos_7* we're going to enable *tpf-admin*, *tpf-work*, and *tpf-primary* to talk to *tpf-db*.

* Start a new terminal in *tpf-firewall*.
* Edit the file */rw/config/qubes-firewall-user-script*
  * Add the following rules:
    * Don't forget to replace the values for **TPF-WORKVM-IP**, **TPF-PRIMARYVM-IP**, **TPF-ADMINVM-IP**, and **TPF-DBVM-IP** below!
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), use the referenced values.

        ```sh
        # Allow tpf-work and tpf-db to talk to each other.
        iptables -I FORWARD 2 -s TPF-WORKVM-IP -d TPF-DBVM-IP -j ACCEPT
        iptables -I FORWARD 2 -s TPF-DBVM-IP -d TPF-WORKVM-IP -j ACCEPT
        # Allow tpf-primary and tpf-db to talk to each other.
        iptables -I FORWARD 2 -s TPF-PRIMARYVM-IP -d TPF-DBVM-IP -j ACCEPT
        iptables -I FORWARD 2 -s TPF-DBVM-IP -d TPF-PRIMARYVM-IP -j ACCEPT
        # Allow tpf-admin and tpf-db to talk to each other.
        iptables -I FORWARD 2 -s TPF-ADMINVM-IP -d TPF-DBVM-IP -j ACCEPT
        iptables -I FORWARD 2 -s TPF-DBVM-IP -d TPF-ADMINVM-IP -j ACCEPT
        ```

* Now run the */rw/config/qubes-firewall-user-script* script to enable the rules right now for the current session, as this file only runs on bootup.

    ```sh
    sudo /rw/config/qubes-firewall-user-script
    ```

* The *tpf-db* VM and *tpf-primary*, *tpf-work* and *tpf-admin* HVMs should now to be able to talk to each other.
* Next we want to add a hostname entry in */etc/hosts* on *tpf-work*, *tpf-admin*, and *tpf-primary* for *tpf-db*.
  * Repeat the following directions on each of the above mentioned HVMs (except *tpf-db* itself):
  * From a terminal in the appropriate HVM edit the */etc/hosts* file.
    * Add a line like the following:
      * Don't forget to replace the value for **TPF-DBVM-IP** below!
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is the **_TPF-DBVM-IP_** setting value.

        ```
        TPF-DBVM-IP  db.tpf.local db
        ```
[Return to TOC](#toc)


<a name="tpfdb_autostart"/></a>
### Enable VM autostart on boot and crash

Because this VM is custom we need a custom way to have it automatically start on boot, restart automatically on failure/crash, and shutdown properly.  We can achieve this via *systemd*.  

Unfortunately, for several reasons related to how services/sessions in Qubes work, we need to create separate systemd service files for startup and shutdown in order to ensure reliable operation.  In particular we need to create a systemd timer to ensure the HVM does not start until the GUI is fully up and running.

* In a terminal in *dom0*:
  * Create a file named `/usr/lib/systemd/system/tpf-db-hvm-startup.service` with the following contents:

      ```
      [Unit]
      Description=Start the tpf-db HVM, restart on HVM crash/shutdown.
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
      ExecStart=/bin/qvm-start tpf-db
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
      PIDFile=/var/run/qubes/qubesdb.tpf-db.pid
      
      [Install]
      WantedBy=graphical.target
      ```

  * Create a file named `/usr/lib/systemd/system/tpf-db-hvm-startup.timer` with the following contents:

      ```
      [Unit]
      Description=Start the tpf-db HVM with a timer, ensuring it starts when the GUI has been fully loaded.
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
      Unit=tpf-db-hvm-startup.service
      
      [Install]
      WantedBy=graphical.target
      ```

  * Create a file named `/usr/lib/systemd/user/tpf-db-hvm-shutdown.service` with the following contents:

      ```
      [Unit]
      # This script ensures that the HVM will be stopped at user logout/shutdown, 
      # otherwise the system will hang on shutdown/reboot.
      Description=Stop the tpf-db VM on user logout/system shutdown.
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
      ExecStop=/bin/sudo /bin/qvm-shutdown tpf-db --force --wait

      [Install]
      WantedBy=default.target
      ```

  * Then enable these service using this command:
    * ⛔⚠ **_IMPORTANT NOTE!_**  These commands should be executed in the *dom0* terminal when **NOT** in **sudo** nor **su** mode (*i.e., not as root or a user with elevated privileges*)!  This is because the second command needs to run as the *tpfadmin* user itself.

      ```sh
      systemctl enable tpf-db-hvm-startup.timer
      systemctl --user enable tpf-db-hvm-shutdown
      systemctl --user start tpf-db-hvm-shutdown
      ```

[Return to TOC](#toc)


<a name="tpfdb_mysql"/></a>
### Set up MySQL

⚠ **_IMPORTANT NOTE!_** - *This section is optional!*  - You only need to follow these instructions if you wish to setup and/or try MySQL!

We're going to install and configure MySQL.  We're going to change the default MySQL *root* user to be instead named *tpfadmin*, and make it so that this user can only log in locally (in *tpf-db*). 

⛔⚠ **_IMPORTANT NOTE!_**  This means you will need to create other users for your application!

* From within the HVM, log in as the *root* user and perform the following operations.
  * Make sure the system is updated

      ```sh
      yum -y update
      ```

  * Install & configure mariadb (mysql)

      ```sh
      yum install -y mariadb mariadb-server
      systemctl start mariadb
      systemctl enable mariadb
      ```

  * Remove extra *MySQL* root users, change root user password, change root username to *tpfadmin*, and add a user named *tpfbackup* for backups (read-only):
    * Replace *TPF-DBVM-MYSQLPASS* and *TPF-DBVM-BKUPMYSQLPASS' below with the new passwords you want.
      * ⛔⚠ **_DO NOT USE THE SAME PASSWORDS!!!_**
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-DBVM-MYSQLPASS_** and **_TPF-DBVM-BKUPMYSQLPASS_** setting values.

        ```sh
        mysql mysql
        DELETE FROM user WHERE user='root' AND host!='localhost';
        SET PASSWORD FOR 'root'@'localhost' = PASSWORD('TPF-DBVM-MYSQLPASS');
        UPDATE user SET user='tpfadmin' WHERE user='root' AND host='localhost';
        CREATE USER 'tpfbackup'@'localhost' IDENTIFIED BY 'TPF-DBVM-BKUPMYSQLPASS';
        FLUSH PRIVILEGES;
        quit
        ```

    * ⚠ NOTE: When you want to access MySQL in the future, you must do so like this:
      * When it asks for the password you must enter the *TPF-DBVM-MYSQLPASS* you set up above.

          ```sh
          mysql -u tpfadmin -p
          ```

  * Enable MySQL access in the firewall.

      ```sh
      firewall-cmd --add-port=3306/tcp
      firewall-cmd --add-port=3306/tcp --permanent
      ```

  * Tell SELinux to allow httpd to connect to the db.
    * `setsebool -P httpd_can_network_connect_db 1`

  * On *tpf-primary* we need to run the SELinux command above as well so any web apps running there can connect to MySQL.
    * On *tpf-primary*:
      * `setsebool -P httpd_can_network_connect_db 1`

⛔⚠ **_IMPORTANT NOTE!_**  Remember, as noted at the start of this section, you can not actually access MySQL remotely until you create a user for your application!

[Return to TOC](#toc)


<a name="tpfdb_neo4j"/></a>
### Set up Neo4j

⚠ **_IMPORTANT NOTE!_** - *This section is optional!*  - You only need to follow these instructions if you wish to setup and/or try Neo4j!

* First, we need to add a YUM repo to our repo list.

  ```sh
  cd /tmp
  wget http://debian.neo4j.org/neotechnology.gpg.key
  rpm --import neotechnology.gpg.key
  ```

* Add the yum repo to */etc/yum.repos.d/neo4j.repo*:

  ```sh
  cat <<EOF>  /etc/yum.repos.d/neo4j.repo
  [neo4j]
  name=Neo4j Yum Repo
  baseurl=http://yum.neo4j.org/stable
  enabled=1
  gpgcheck=1
  EOF
  ```

* Clean out yum caches, so new repo will take effect

  ```sh
  yum clean all
  yum makecache
  ```
  
* Install the neo4j package:
  * `yum install -y neo4j`

* Tweak some things for Neo4j
  * Change the upper limit for network connections...

    ```sh
    echo "neo4j   soft    nofile  40000" >>  /etc/security/limits.conf
    echo "neo4j   hard    nofile  40000" >>  /etc/security/limits.conf
    echo "session    required   pam_limits.so" >>  /etc/pam.d/su
    ```

  * Fix some file permission issues..

    ```sh
    chown -R neo4j.users /var/lib/neo4j
    chown -R neo4j.users /var/log/neo4j
    ```

  * Edit */etc/neo4j/neo4j.conf*:
    * Add the following under this line:

      ```
      #dbms.connector.bolt.listen_address=:7687
      dbms.connector.bolt.listen_address=0.0.0.0:7687
      ```

    * And also under this line:

      ```
      #dbms.connector.http.listen_address=:7474
      dbms.connector.http.listen_address=0.0.0.0:7474
      ```

    * And also under this line:
      ```
      #dbms.connector.https.listen_address=:7473
      dbms.connector.https.listen_address=0.0.0.0:7473
      ```

* Open ports 7473, 7474, and 7687 on the firewall...

  ```sh
  firewall-cmd --add-port 7473/tcp
  firewall-cmd --add-port 7473/tcp --permanent
  firewall-cmd --add-port 7474/tcp
  firewall-cmd --add-port 7474/tcp --permanent
  firewall-cmd --add-port 7687/tcp
  firewall-cmd --add-port 7687/tcp --permanent
  ```

* Tell SELinux to allow TCP connections from httpd to port 7474
  * `semanage port -a -t http_port_t -p tcp 7474`
  * ⛔⚠ **IMPORTANT NOTE:** This command should *also* be run on *tpf-primary* too!  So any web apps can access *Neo4J*...
* Enable the Neo4J service

  ```sh
  systemctl enable neo4j
  ```

* Reboot the *tpf-DB* VM!  We've made a number of changes above which will only go into effect after a reboot.
  * ⚠ Qubes doesn't actually allow VMs to be automatically rebooted, so just shut it down, then you'll have to start it again manually.
* Open a web browser in *tpf-work* and go to the HTTP site:
  * ⛔⚠ **_IMPORTANT NOTE!_**:  Do NOT try the HTTPS site (port 7473)!  It may work in the browser, but logging in (or anything else) will not work, as there is some issue with TLS/SSL and the browser websockets.
  * `http://db:7474/browser/`
  * The first time you log in, use `neo4j` as both the username and password.
  * You will then be asked to supply a new password.
    * ⛔⚠ **_IMPORTANT NOTE!_**  **Do not skip this step!!!**
    * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-DBVM-NEO4JPASS_** setting value.

[Return to TOC](#toc)


<a name="tpfdb_conntrack"/></a>
### Increase *tpf-firewall* network connections

Because we've separated our DBs from *tpf-primary*, this means there will likely be more network traffic occuring in the system as a whole, *especially* in the TPF network.  This traffic all goes through *tpf-firewall*, as the VMs are not allowed to connect directly to each other.  Due to this you may find that the system connections may max out what is allowed, and *tpf-firewall* may start dropping connections!  But thankfully we can remedy this with a few settings changes...

* On *tpf-firewall*, edit */rw/config/rc.local*
  * Add the following lines *above* the *sudo /rw/config/qubes-firewall-user-script* line:

    ```sh
    sysctl -w net.nf_conntrack_max=30000
    sysctl -w net.netfilter.nf_conntrack_max=30000
    echo "7500" >  /sys/module/nf_conntrack/parameters/hashsize
    ```

* ⛔⚠ **_IMPORTANT NOTE:_**  If you think you are running into issues relating to network connections, including the above connection tracking, rate limiting, or other firewall issues, you may want to try the following to help your troubleshooting:

* On *tpf-firewall* run this command:
  * `journalctl -f`
* This will allow you to see/follow the system journal in real-time.  If any firewall issues pop up, you may see messages here!  If you are able to duplicate the issues on-demand then this can be extremely helpful to watch in real-time.


[Return to TOC](#toc)


<a name="tpfadminspa"/></a>
## Set up *Single Packet Authorization (SPA)* on *tpf-admin*

⚠ **_IMPORTANT NOTE!_**  This step is **optional**.  However, it is **highly recommended** that you set this up, or set up some other way of protecting *SSH* access to *tpf-admin*!

What is *Single Packet Authorization (SPA)*?  It's a way of protecting network access so that only authorized clients may access a resource.  For our purposes, we want to protect SSH on *tpf-admin*.  With *SPA* we can set it up so that anyone scanning *tpf-admin* will not see the SSH port (22) open.  Only when using a specially crafted packet, also called a *knock*, will that client (based on client IP address) then be allowed to establish a connection.  There is a small window of time in which the initial connection can be established.  After the client has connected, there is no further time-limit on the connection specified by the SPA server.

More information about *SPA* can be found [here](http://www.cipherdyne.org/fwknop/docs/SPA.html).

*SPA* is a different, and more advanced, form of [*port-knocking*](https://en.wikipedia.org/wiki/Port_knocking). 

The name of the *SPA* server and client we're going to be using is *fwknop*, which stands for *Firewall Knock Operator*.  

* Install the *fwknop* server: 
  * From the *tpf-admin* VM as *root*:
    * `yum install -y fwknop`
* Install the *fwknop* client on *tpf-work*:
  * `sudo yum install -y fwknop`
  * ⛔⚠ **_IMPORTANT NOTE!_**  Do **NOT** attempt to start the *fwknop* service yet!!!
* Next we need to generate the client keys which the *fwknop* server on *tpf-admin* will use to authorize the *fwknop* client on *tpf-work*.
  * From *tpf-work* (**not** as *root*):
    * Replace *TPF-WORKVM-IP* and *TPF-ADMINVM-IP* below with the correct IP addresses.
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet) use the referenced setting values!
    * `fwknop -A tcp/22 -a TPF-WORKVM-IP -D admin --key-gen --use-hmac --save-rc-stanza`
    * A file named *~/.fwknoprc* should have been created which contains a section for the *tpf-admin* server (by it's IP).  There are two important settings here, **KEY_BASE64** and **HMAC_KEY_BASE64**.  These are what will be used by the server to authenticate this client.
* We must now get this information to *tpf-admin*.  The easiest way to do this is to put the information in a file and SSH it to *tpf-admin*.
  * Replace *TPF-WORKVM-IP* and *TPF-ADMINVM-IP* below with the correct IP addresses.
      
  ```sh
  cat ~/.fwknoprc | grep BASE64 > ~/fwknopinfo.txt
  scp ~/fwknopinfo.txt tpf@admin:/tmp
  ```

  * From *tpf-admin*, as *root*:
    * We need to add the client information to the *fwknop* server config.
      * Edit the file */etc/fwknop/access.conf*: 
        * Find the following section:

          ```
          SOURCE              ANY
          KEY_BASE64          __CHANGEME__
          HMAC_KEY_BASE64     __CHANGEME__
          ```

        * Remove the two lines for *KEY_BASE64* and *HMAC_KEY_BASE64*.
        * In the *SOURCE* line, change *ANY* to the IP address of the *tpf-work* VM, so something like this:
          * Replace *TPF-WORKVM-IP* below with the correct IP address.
          * `SOURCE              TPF-WORKVM-IP`
        * Now, directly below the *SOURCE* line, where we just deleted the other two lines, we need to read in the file that we just transferred from *tpf-work*, or just copy and paste the information.
          * The instructions for this vary from text editor to text editor.  For *vm/vim* you can do the following:
            * `:read /tmp/fwknopinfo.txt`
         * You may also wish to put in a comment ABOVE the *SOURCE* line to note what this section is for... i.e., something like `#TPF-Work`.
* Before we start the *fwknop* server we must STOP the firewall from allowing SSH through.
  * `firewall-cmd --remove-service=ssh`
* Now start the *fwknop* server:
  * `systemctl start fwknopd`
* Let's try it... from *tpf-work* (**not** as *root*):
  * You should now **NOT** be able to SSH to *tpf-admin*:
    * `ssh tpf@admin`
  * To open the connection for this client, do the following:
    * `fwknop -n admin`
  * You should now have a window of 60 seconds to be able to SSH to *tpf-admin* from *tpf-work*. 
    * `ssh tpf@admin`
    * ⚠ **_NOTE!_** If it doesn't work, wait a few seconds after the knock, then try again.  It's possible the firewall rules on *tpf-admin* weren't adjusted fast enough.
    * Note that *tpf-admin* should only be accessible from *tpf-work* during this window.  Attempting to SSH to *tpf-admin* from any other VM should **NOT** work!
* If everything went well, let's set the *fwknop* service to start on boot, as well as permanently stop the firewall from allowing SSH:
  * From *tpf-admin*, as *root*:

    ```sh
    systemctl enable fwknopd
    firewall-cmd --remove-service=ssh --permanent
    ```

* At this point you must now generate *fwknop* keys for any client that you wish to allow access to *tpf-admin*.
  * There are clients for Windows, MacOS, Linux, Android, and iPhone.
* Next, we must set this up so it works from the outside world.  *fwknop* monitors network port 62201 for activity.  While we do **not** need to open that port on *tpf-admin*, *fwknop* handles that internally, we **do** need to open that port on **tpf-firewall** and **sys-net** so that the *knock* requests make it to *tpf-admin*.
  * On *tpf-firewall*, edit the file */rw/config/qubes-firewall-user-script*
    * We need to find the section in which we originally enabled access to SSH on port 22, search for `dport 22`.
    * There should be two lines in which `dport 22` appears.  Beneath each of these two lines we need to add another line very similar to the line with `dport 22`.  Therefore, the easiest thing to do would be to copy and paste the line under itself (keeping the original line but adding a 2nd copy).  
      * Then edit the new line and change `tcp` to `udp` and change `22` to `62201`
      * Do this for both of the lines in which `dport 22` appears!!!  There should be **TWO**!
    * We should end up with the first section looking something like this:
      * *TPF-FIREWALLVM-IP* below should be replaced with the correct IP address.
      * *TPF-SSH* is the name of the firewall rule and should be as-is, it should **not** be changed.

      ```sh
      iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 22 -d TPF-FIREWALLVM-IP -j TPF-SSH
      iptables -t nat -A PREROUTING -i eth0 -p udp --dport 62201 -d TPF-FIREWALLVM-IP -j TPF-SSH
      ```

    * And the second section should look something like this:
      * *TPF-ADMINVM-IP* below should be replaced with the correct IP address:

      ```sh
      iptables -I FORWARD 4 -d TPF-ADMIN-VM -p tcp --dport 22 -m conntrack --ctstate NEW -j TPF-SSH
      iptables -I FORWARD 4 -d TPF-ADMIN-VM -p udp --dport 62201 -m conntrack --ctstate NEW -j TPF-SSH
      ```

  * Now we're basically going to do the exact same thing on the *sys-net* VM...
    * On *sys-net*, edit the file */rw/config/qubes-firewall-user-script*
      * We need to find the section in which we originally enabled access to SSH on port 22, search for `dport 22`.
      * There should be two lines in which `dport 22` appears.  Beneath each of these two lines we need to add another line very similar to the line with `dport 22`.  Therefore, the easiest thing to do would be to copy and paste the line under itself (keeping the original line but adding a 2nd copy).  
      * Then edit the new line and change `tcp` to `udp` and change `22` to `62201`
      * Do this for both of the lines in which `dport 22` appears!!!  There should be **TWO**!
    * We should end up with the first section looking something like this:
      * *QUBES-EXTIP* and *QUBES-SYSNET-IFNAME* below should be replaced with the correct information:
      * *TPF-PORTS* is the name of the firewall rule and should be as-is, it should **not** be changed.

        ```sh
        iptables -t nat -A PREROUTING -i QUBES-SYSNET-IFNAME -p tcp --dport 22 -d QUBES-EXTIP -j TPF-PORTS
        iptables -t nat -A PREROUTING -i QUBES-SYSNET-IFNAME -p udp --dport 62201 -d QUBES-EXTIP -j TPF-PORTS
        ```

    * We should end up with the second section looking something like this:
      * *TPF-FIREWALLVM-IP* below should be replaced with the correct IP address:
      * *TPF-PORTS* is the name of the firewall rule and should be as-is, it should **not** be changed.

        ```sh
        iptables -I FORWARD 2 -d TPF-FIREWALLVM-IP -p tcp --dport 22 -m conntrack --ctstate NEW -j TPF-PORTS
        iptables -I FORWARD 2 -d TPF-FIREWALLVM-IP -p udp --dport 62201 -m conntrack --ctstate NEW -j TPF-PORTS
        ```

* We should now have everything we need.  However, at this point a complete reboot of the Qubes system is in order, as we need to ensure that all the changes we've made are permanent and function correctly upon reboot!
  * ⟳ Reboot Qubes!
  * After Qubes fully reboots, SSH access to *tpf-admin* should **not** work unless you use *fwknop* to send a *knock*!
  * Ensure to install the *fwknop* client on any device you wish to access *tpf-admin*.
  * Test access from the outside world!
    * For each new client, you will need to add the client info to the */etc/fwknop/access.conf* file on *tpf-admin* and then restart the *fwknopd* service.
    * For clients coming in from the outside world, unless they have a static IP, you may use the following line for the *SOURCE* line in *access.conf*:
      * `SOURCE              ANY`
* ⚠ **_IMPORTANT NOTE!_**  To temporarily disable *fwknop* and allow access to SSH, you can stop both *fwknop* and *firewalld* for a **very short** amount of time, just the time needed to transfer whatever you need to transfer:
  * On *tpf-admin* as *root*:

    ```sh
    systemctl stop fwknopd
    systemctl stop firewalld
    ```

  * When done, to re-enable the *fwknop* service and *firewalld*:

    ```sh
    systemctl start firewalld
    systemctl start fwknopd
    ```

  * This is helpful for situations where you need to add new client info by transferring the info from the client to *tpf-admin*!

[Return to TOC](#toc)


<a name="tpfqubesremote"/></a>
## Set up simple remote management of basic Qubes functions

Assuming *TPF* will be installed on a server in a rack or closet somewhere, it's highly likely that, especially after initial testing/configuring, you won't be able to access the Qubes GUI any longer.  That means no direct access to *dom0*.  This, in turn, means you will not be able to do certain things like reboot or shutdown the machine remotely and/or perform Qubes updates.  Therefore, we need to create a simple, yet secure, way to do this.

There are other methods out there which can enable access to *dom0*.  [The GitHub user *Rudd-O* has a number of projects to make this possible](https://github.com/Rudd-O?tab=repositories&q=qubes).  However, they involve exposing *dom0* to the outside world via *SSH* and networking (except, of course, the *VPN* methods).

Since we have already created, and protected, a method to access SSH on *tpf-admin* from the outside world, why not continue to use it?

As mentioned before Qubes *dom0* has the capability of reading files from another VM directly.  But also noted is the fact that this does not work with our *CentOS* VMs.  It does, however, work for *tpf-work*.  But this VM is not meant to be always running.  And in *production*, it might not even exist as it is completely optional. However, *dom* **can** access *tpf-firewall*.  And we can set up *tpf-firewall* so it can access *tpf-admin*.  Therefore, we can create method where certain commands initiated on *tpf-admin* could be received by *dom0*, causing certain actions to be performed.

Of course, by doing this, we are somewhat exposing more attack surface, but the trade-off is that we can actually do some *vital* Qubes functions remotely.

[Return to TOC](#toc)


<a name="tpfqubesremote_prereq"/></a>
### *tpf-firewall* prerequisite work

Although our *CentOS* HVMs are standard installations, *tpf-firewall* is not.  It is based off a Qubes *template VM*.  Because of this, we can not just create users nor install software on a *template VM*.  Actually we can, but if we were to reboot it or the system as a whole those changes would be lost.  This can be done, but it must be done in a certain manner specific to Qubes.

* Enable the *crond* service on *tpf-firewall*:
  * This one is fairly simple... from a terminal in *dom0* do:
    * `qvm-service -e tpf-firewall crond`
* Add *tpf-admin* VM IP to */etc/hosts*
  * Unfortunately, */etc/hosts* on *tpf-firewall* gets re-written upon reboot.  Therefore we must add an entry into */rw/config/rc.local* to do it for us upon each reboot.
  * On *tpf-firewall*, edit the file */rw/config/rc.local*
  * Add the following line:
    * Don't forget to replace the value for **TPF-ADMINVM-IP** below!
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is the **_TPF-ADMINVM-IP_** setting value.

        ```
        echo "TPF-ADMINVM-IP  admin.tpf.local admin" >> /etc/hosts
        ```

* Then we want to permanently install the *fwknop* package.  
  * In order to do this, we must start the original template that the *tpf-firewall* template was created with.  This is the *fedora-23* template.
  * Start the *fedora-23* template.  
    * This is just like any other VM... in the Qubes-VM Manager GUI, find *fedora-23*, right-click on it, and select *Start/Resume VM*.  
  * Once started, start a terminal in the *fedora-23* template.  
    * This is also just like any other Qubes VM... click on the *Application Launcher Menu*, click on *Template: fedora-23*, then click on *fedora-23: Terminal*
  * Install the *fwknop* package
    * `sudo yum install -y fwknop`
  * Stop the *fedora-23* VM.
    * `sudo shutdown -h now`
* The last item is not hard, but needs some explanation.  Just as above, in relation to the software packages, if we just created a user in *tpf-firewall* it would go away during a reboot.  However, the users home directory **would** still be there after a reboot, because anything in **/home** is saved.  Therefore, we're going to set up the system so that it creates the *TPFCmd* user upon each boot.  We don't need a password for this user, since we're using it for an automated function only.  Additionally we want to ensure the ownership of the /home/TPFCmd directory is correct, as well as the /var/spool/cron/TPFCmd cron file (to be created in a later step below).
  * Start a terminal in the *tpf-firewall* VM.
  * Edit the file */rw/config/rc.local*
    * Add these lines:
      
      ```sh
      useradd TPFCmd
      chown -R TPFCmd /home/TPFCmd /var/spool/cron/TPFCmd
      ```

* Now the stage should be set.  However, in order for all this to work, the *tpf-firewall* VM must be restarted.  If we only restarted the *tpf-firewall* VM, it would wreck havoc with the networking in our other VMs.  Therefore, it is recommended that the entire system be rebooted at this point.
  * ⟳ Reboot Qubes!

[Return to TOC](#toc)


<a name="tpfqubesremote_adminscript"/></a>
### Create *TPFCmd* user and script on *tpf-admin*

* First we need to create the *TPFCmd* user on *tpf-admin*:
  * On *tpf-admin* as *root*:
    * `useradd TPFCmd`
  * Give the *TPFCmd* user a password.
    * ⛔⚠ **_IMPORTANT NOTE!_ This user will be capable of remotely shutting down / rebooting the entire system.  It needs an appropriate password!  Use established best practices here.**
    * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-ADMINVM-TPFCMDPASS_** setting value.
    * `passwd TPFCmd`
  * Become the *TPFCmd* user:
    * `su TPFCmd`
  * Go to your home user directory:
    * `cd`
  * Now create a new file named */home/TPFCmd/tpfcmd.sh* and add these contents (copy and paste is your friend here!):

    ```sh
    #!/bin/bash                                                                     
                                                                                    
    tpfdir='/home/TPFCmd'                                                           
    tpfqueue="$tpfdir"'/tpfqueue.dat'                                               
    tpflog="$tpfdir"'/tpfqueue.log'                                                 
                                                                                
    cmdLog ()                                                                       
    {                                                                               
        echo $cmd >> $tpfqueue                                                      
        echo `date -Is`" ("`echo $SSH_CLIENT | awk '{print $1}'`"): $cmd" >> $tpflog
    }                                                                               
                                                                                    
    case $1 in                                                                      
        'reboot-tpf')                                                               
            cmd='reboot-tpf'                                                        
            cmdLog $cmd                                                             
            ;;                                                                      
        'shutdown-tpf')                                                             
            cmd='shutdown-tpf'
            cmdLog $cmd
            ;;                                                                      
        'update-tpf')
            cmd='update-tpf'
            cmdLog $cmd
            ;;                                                                      
        'help' | *)                                                                 
            echo "Syntax:                                                           
            $0 <COMMAND>                                                            
                                                                                
    List of commands:                                                               
    reboot-tpf:  Reboot the entire TPF server.                                      
    shutdown-tpf:  Shutdown the entire TPF server.                                  
    update-tpf:  Install TPF dom0 updates.                                          
    help:  This help text.                                                          
    ";                                                                              
            ;;                                                                      
    esac                                                                            
    ```

  * Set the new script to be executable only by the *TPFCmd* user:
    * `chmod 700 tpfcmd.sh`

[Return to TOC](#toc)


<a name="tpfqubesremote_ssh"/></a>
### Enable *tpf-firewall* SSH access to *tpf-admin*

The first thing we need to do is to enable *tpf-firewall* SSH access to *tpf-admin*.  This means setting up *tpf-firewall* as a *fwknop* client.

* On *tpf-firewall*, **not** as a *root* user:
  * First install *fwknop*:
    * `sudo yum install -y fwknop`
  * We're now going to create a new user (*TPFCmd*) on *tpf-firewall* to keep this functionality somewhat separate.
    * `sudo useradd TPFCmd`
  * Now become the new *TPFCmd* user:
    * `sudo su TPFCmd`
  * Then create the client information for *tpf-firewall*:
    * Replace *TPF-NETWORK-GW* below with the correct IP address.
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet) use the referenced setting values!
    * `fwknop -A tcp/22 -a TPF-NETWORK-GW -D admin --key-gen --use-hmac --save-rc-stanza`
  * Now we need to copy this information to *tpf-admin*.  The easiest way to do this would be to open a new terminal in *tpf-work*, then ssh to *tpf-admin*, that way we can use the [Qubes copy and paste functionality](https://www.qubes-os.org/doc/copy-paste/) between VMs as well as make use of it's already set up *fwknop* client for the *tpf-admin* VM.
    * Open a terminal in *tpf-work*.
    * Send a *knock*:
      * `fwknop -n admin`
    * SSH to *tpf-admin*
      * `ssh tpf@admin`
    * Now become root and edit the file */etc/fwknop/access.conf*
      * Leave this open for the next step.
  * Back on *tpf-firewall*, let's display the necessary info:
    * `cat ~/.fwknoprc | grep BASE64`
  * Now copy the two resulting lines (i.e., *KEY_BASE64* and *HMAC_KEY_BASE64*).
  * Flip back to *tpf-admin* where we should already be editing */etc/fwknop/access.conf*.
  * Under our already existing lines for *tpf-work*, we need to create a new section, starting with a *SOURCE* line.  Then paste the two *KEY_BASE64* and *HMAC_KEY_BASE64* lines underneath the *SOURCE* line.  
    * When finished we should have something that looks like:

      ```
      # TPF-Firewall (TPFCmd)
      SOURCE TPF-NETWORK-GW                                                               
      KEY_BASE64                  BASE64GibberishHere
      HMAC_KEY_BASE64             BASE64GibberishHere
      ```

  * Now save the file and restart the *fwknop* service:
    * `systemctl restart fwknopd`

  * Now, on *tpf-firewall* as the *TPFCmd* user, we should be able to use *fwknop* and access *tpf-admin* via SSH:
    * This will fail:
      * `ssh tpf@admin`
        * **NOTE:** If this does **not** fail, you may still be within the window from a previous *knock*.  Wait a full 60 seconds and try again, ensuring it fails.
    * So issue a *knock*:
      * `fwknop -n admin`
    * Then try it again...
      * `ssh tpf@admin`
    * If all is well, you should be able to log in!
      ⚠ **_NOTE!_** If it doesn't work, wait a few seconds after the knock, then try again.  It's possible the firewall rules on *tpf-admin* weren't adjusted fast enough.
  * Next, let's set up SSH access from *tpf-firewall* to *tpf-admin* for the *TPFCmd* user using SSH keys.
    * Still on *tpf-firewall* as the *TPFCmd* user...
      * `mkdir ~/.ssh;chmod 700 ~/.ssh;ssh-keygen -t rsa -f ~/.ssh/id_rsa -P ""`
    * Now copy the keys to the *TPFCmd* user on *tpf-admin*.  Of course, we will need to issue a *knock* here...
      * `fwknop -n admin`
      * `ssh-copy-id TPFCmd@admin`
        * If this step hangs, you may need to cancel it and ensure you can SSH to *tpf-admin* like we did above when we set up *fwknop* for the new *TPFCmd* user.  That way, the *tpf-admin* server keys are added to the new users SSH known hosts.  Once this is done, then re-run the above commands and it should work (don't forget to run the *fwknop* command too!).
    * We should now be able to SSH from the *TPFCmd* user on *tpf-firewall* to *tpf-admin* as its *TPFCmd* user without a password...
      * `fwknop -n admin`
      * `ssh TPFCmd@admin`
        * **THIS SHOULD NOT ASK FOR A PASSWORD!!!**

[Return to TOC](#toc)


<a name="tpfqubesremote_firewallscript"/></a>
### Create script on *tpf-firewall*

What we're going to do now is create a script on *tpf-firewall* for the *TPFCmd* user which will automatedly copy the contents of the */home/TPFCmd/tpfqueue.dat* file then remove it.  This file will then be available on *tpf-firewall*, from which *dom0* will be able to automatedly grab it.

* On *tpf-firewall* as the *TPFCmd* user:
  * Create a file named */home/TPFCmd/tpfgetqueue.sh* and add these contents (copy and paste is your friend here!):

    ```sh
    #!/bin/bash
    
    tpfdir='/home/TPFCmd'
    tpfqueue="$tpfdir"'/tpfqueue.dat'
    tpfadminvmip='admin'
    
    fwknop -n $tpfadminvmip
    sleep 5
    data=`ssh TPFCmd@"$tpfadminvmip" 'if test -f ~/tpfqueue.dat; then cat ~/tpfqueue.dat; \rm -f ~/tpfqueue.dat; fi'`
    
    if test "$data" != ""
    then
            echo $data >> $tpfqueue
    fi
    ```  
* Make the script executable only by the *TPFCmd* user...
  * `chmod 700 tpfgetqueue.sh`
* Now we want to automate it so this script runs every minute via *cron*.
  * `crontab -e`
  * This will open a text editor.
  * Add this line:
    
    ```
    * * * * * /home/TPFCmd/tpfgetqueue.sh
    ```

  * Save the file.
* Now we want to test this whole thing!
  * We want to have two terminals open... one in *tpf-firewall* as the *TPFCmd* user, and one in *tpf-admin* as the *TPFCmd* user.  Both should be in the *TPFCmd* users home directory (*/home/TPFCmd*).
  * In the *tpf-firewall* terminal, issue these commands:

    ```sh
    cd ~
    \rm -f tpfqueue.dat
    watch -n1 ls -l
    ```

  * This will show all the files in the *TPFCmd* users home directory, refreshing once per second. 
    * Note that there should **not** be a file named *tpfqueue.dat*.
  * In the *tpf-admin* terminal issue these commands:

    ```sh
    cd ~
    \rm -f tpfqueue.dat
    ./tpfcmd.sh update-tpf
    watch -n1 ls -l
    ```

  * This will show all the files in the *TPFCmd* users home directory, refreshing once per second. 
    * Note that there **should** be a file named *tpfqueue.dat*.
  * At the start of the next minute the *cron* service on *tpf-firewall* should automatically run the */home/TPFCmd/tpfgetqueue.sh* script, which should copy the file */home/TPFCmd/tpfqueue.dat* (if it exists) from *tpf-admin*, then delete it from *tpf-admin*, leaving it only on *tpf-firewall*.
    * So, you should notice the file disappear from the *tpf-admin* terminal then appear on the *tpf-firewall* terminal. 
      * If you missed it, or just want to watch it again, re-run the same commands above in both terminals.
      * ⚠ If you don't know how to exit the *watch* process, hit *CTRL-C*.
  * ⛔⚠ **_IMPORTANT NOTE!_**  If this process is not working then you must stop, fix the issue, and verify it is working before continuing!!!

[Return to TOC](#toc)


<a name="tpfqubesremote_dom0script"/></a>
### Create script on *dom0*

At this point we have a way to run our new script to issue commands, and we have a process in place to get the resulting commands transferred from *tpf-admin* to *tpf-firewall*.  Next we need to create a process in *dom0* to now fetch these commands from *tpf-admin* and then act upon them.

* Open a terminal in *dom0*.
* Issue the following commands:

  ```sh
  cd
  mkdir TPFCmd
  cd TPFCmd
  ```

* Now create a file named *tpfcmd.sh* and add these contents to it:

  ```sh
  #!/bin/bash
  
  tpfdir='/home/tpfadmin/TPFCmd'
  tpffile="$tpfdir"'/tpfqueue.dat'
  tpflog="$tpfdir"'/tpfqueue.log'
  tpfoutput="$tpfdir"'/tpfqueueoutput.log'
    
  startlogoutput ()
  {
          echo "" >> $tpfoutput
          echo "------------------------------" >> $tpfoutput
          echo `date -Is`': '"$cmd" >> $tpfoutput
  }
   
  endlogoutput ()
  {
          echo "" >> $tpfoutput
          echo `date -Is`': (FINISHED) '"$cmd" >> $tpfoutput
          echo "------------------------------" >> $tpfoutput
          echo `date -Is`': (FINISHED) '"$cmd" >> $tpflog
  }
  
  shutdowmvs ()
  {
          exec qvm-shutdown --all --wait --wait-time=120 --force 1>>$tpfoutput 2>>$tpfoutput
  }
  
  # We are sleeping here for 15 seconds as we want to give time for the file
  # transfer to happen from tpf-admin to tpf-firewall.
  sleep 15
  
  \rm -f $tpffile
  qvm-run --pass-io tpf-firewall 'sudo cat /home/TPFCmd/tpfqueue.dat' > $tpffile 2>/dev/null
  qvm-run tpf-firewall 'sudo \rm -f /home/TPFCmd/tpfqueue.dat' 2>/dev/null
  
  if test -f $tpffile
  then
          cmds=`cat $tpffile`
          \rm -f $tpffile
  
          for cmd in $cmds
          do
                  echo '-'$cmd
                  echo `date -Is`': '"$cmd" >> $tpflog
  
                  case $cmd in
                          'reboot-tpf')
                                  startlogoutput
                                  sudo shutdown -r now
                                  endlogoutput
                          ;;
                          'shutdown-tpf')
                                  startlogoutput
                                  sudo shutdown -h now
                                  endlogoutput
                          ;;
                          'update-tpf')
                                  startlogoutput
                                  sudo qubes-dom0-update -y 1>>$tpfoutput 2>>$tpfoutput
                                  endlogoutput
                          ;;
                  esac
          done
  fi
  ```

* Make the file executable: 
  * `chmod 700 tpfcmd.sh`
* Now we want to automate it so this script runs every minute via *cron*.
  * `crontab -e`
  * This will open a text editor.
  * Add this line:
    
    ```
    * * * * * /home/tpfadmin/TPFCmd/tpfcmd.sh
    ```

  * Save the file.

[Return to TOC](#toc)


<a name="tpfqubesremote_testit"/></a>
### Test it!

We should now be able to do a full test.  We'll start with just asking TPF/Qubes to do a system update.

* Open a terminal to *tpf-admin* (don't forget to issue the *knock* via *fwknop*!)
* Become root
* Then become the *TPFCmd* user
  * `su TPFCmd`
* Now go to the *TPFCmd* users home directory then issue the command to do a system update:

  ```sh
  cd ~
  ./tpfcmd.sh update-tpf
  ```

* Now open a *dom0* terminal and go to the *TPFCmd* directory.
  * `cd ~/TPFCmd`
* Within one and a half minutes our command should execute.
  * When our script gets a command, it will create a log entry before executing the command itself.
    * These log entries are in the *tpfqueue.log* file.  
  * While the command is running, if there is any output, that will be sent to the *tpfqueueoutput.log* file.
  * So, when the command first executes, there should be a line in *tpfqueue.log* which looks something like this:
    * NOTE:  The first set of numbers is the year, month, and day.  The second set of numbers (after the underscore) is the hour, minute, and second.
    * `2017-07-05T14:43:23+0000: update-tpf`
    * This notes that on the specified date and time, the *update-tpf* command was received and the corresponding action was initiated by our script. 
      * In this case, the action is the command to update *dom0*.
 * When the command finishes execution there will be another line in *tpfqueue.log* which looks something like this:
   * `2017-07-05T14:43:55+0000: (FINISHED) update-tpf`
   * This notes that on the specified date and time, the command associated with *update-tpf* finished execution.
   * ⚠ **_IMPORTANT NOTE!_**  The *shutdown-tpf* and *reboot-tpf* commands will not create a second entry, as those commands don't actually finish until the machine is shutdown or rebooted!
   * Additionally, any output given by these commands should be in the *tpfqueueoutput.log* file for review.
* *Congratulations!*  We now have some very basic remote control over our *TPF* server.
  * To run our script remotely, SSH into the server (into the *tpf-admin*, not forgetting to *knock*!).
  * Become the root user
  * Become the *TPFCmd* user
    * `su TPFCmd`
  * Then go to the *TPFCmd* users home directory and run the *tpfcmd.sh* script.

    ```sh
    cd ~
    ./tpfcmd.sh
    ```

  * If you run the *tpfcmd.sh* script above without arguments it will give you a list of available commands.
* You should now attempt to remotely reboot the server.  Remember, there may be a lag of up to a minute and a half between the time you execute the *tpfcmd.sh* command on *tpf-admin*, and the time it is actually run by *dom0*!

[Return to TOC](#toc)
