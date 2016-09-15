These are the detailed steps required to set up a track1 install.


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
  * [Enable networking between *tpf-keycloak* and *tpf-work* and *tpf-proxy*](#tpfkc_worknet)
  * [Set up Keycloak](#tpfkc_kc)
  * [Enable VM autostart on boot and crash](#tpfkc_autostart)
  * [Set up proxy VM for access to Keycloak](#tpfkc_proxy)
* [Create TPF Test Project VM](#tpftest)
  * [Clone stock CentOS HVM to new Test Project VM](#tpftest_clone)
  * [Configure networking / hostname / hosts](#tpftest_net)
  * [Enable networking between *tpf-test* and *tpf-work* and *tpf-proxy*](#tpftest_worknet)
  * [Enable VM autostart on boot and crash](#tpftest_autostart)
* [Create test web app](#tpftestapp)
  * [Install Apache & PHP](#tpftestapp_rpms)
  * [Configure proxy to access test web app](#tpftestapp_proxy)
  * [Create a new client in Keycloak for our test web app](#tpftestapp_kcclient)
* Configure networking / port forwarding
* [Other / Optional VMs](#othervms)


<a name="beforestarting"/>
## Before starting...
Installing *TPF* is not a simple process.  There are many, many steps.  And they must be done mostly in order.  Therefore it may be advisable to print out the following two documents:
* [Track1-Install Overview](track1-Install_Overview) - This can be used to *check off* items as you accomplish them.  Also for taking notes.
* 📝 [Track1-Settings Cheat Sheet](track1-settings_cheat_sheet) - This can be used to write down important information about your install.  **_PLEASE PRINT THIS BEFORE STARTING!_**
  * Passwords - There are more than a few!
  * IP addresses - There are more than a few of these too!
  * Other various settings - There are more than a *more than a* few of these.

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

📌⛔⚠ **_IMPORTANT NOTE!_ This entire section (for _TPF Keycloak VM_), have not yet been fully verified with Qubes**

[Return to TOC](#toc)


<a name="tpfkc_clone"/>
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

  * Set the HVM to automatically start when Qubes boots up

      ```sh
      qvm-prefs -s tpf-keycloak autostart true
      ```

  * Get the IP address for the new VM:

      ```sh
      qvm-ls -n tpf-keycloak
      ```

    * The IP address is in the *ip* column
      * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), write this down for the **_TPF-KCVM-IP_** setting value.
  * Start the HVM manually (unless you are going to reboot)

      ```sh
      qvm-start tpf-keycloak
      ```


[Return to TOC](#toc)


<a name="tpfkc_net"/>
### Configure networking / hostname / hosts

* From within the HVM, log in as the *root* user and perform the following operations.
  * Change the user passwords
    * Because we just cloned the *stock CentOS 7 HVM*, The *root* and *tpf* user passwords are the same as those used in that HVM (*stock CentOS 7 HVM*).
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
      * Also add a new line for *proxy.theplatformframework.com*
        * Ensure to point at the correct IP address for the *tpf-proxy* HVM.
          * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), this is the **_TPF-PROXYVM-IP_** setting value.
* Now reboot the keycloak HVM.  
  * ⚠ Qubes doesn't actually allow VMs to be automatically rebooted, so just shut it down, then you'll have to start it again manually.

[Return to TOC](#toc)


<a name="tpfkc_worknet"/>
### Enable networking between *tpf-keycloak* and *tpf-work* and *tpf-proxy*.

Just like we did previously with *tpf-stock_centos_7* we're going to enable *tpf-work* and *tpf-proxy* to talk to *tpf-keycloak*.

* Start a new terminal in *tpf-firewall*.
* Edit the file */rw/config/qubes-firewall-user-script*
  * Add the following rules:
    * Don't forget to replace the values for **TPF-WORKVM-IP**, **TPF-PROXYVM-IP**, and **TPF-KCVM-IP** below!
        * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), these are the **_TPF-WORKVM-IP_**, **TPF-PROXYVM-IP**, AND **TPF-KCVM-IP** setting values.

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
        * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), this is the **_TPF-KCVM-IP** setting value.

        ```
        TPF-KCVM-IP  keycloak.theplatformframework.com keycloak
        ```

* Now we need to do the same thing in */etc/hosts* on *tpf-proxy* for *tpf-keycloak*.
  * From a terminal in *tpf-proxy* edit the */etc/hosts* file.
    * Add a line like the following:
      * Don't forget to replace the value for **TPF-KCVM-IP** below!
        * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), this is the **_TPF-KCVM-IP** setting value.

        ```
        TPF-KCVM-IP  keycloak.theplatformframework.com keycloak
        ```

[Return to TOC](#toc)


<a name="tpfkc_kc"/>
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

  * Remove extra *MySQL* root users, change root user password, and change root username to *tpfadmin*:
    * Replace *TPF-KCVM-MYSQLPASS* below with the new password you want.
      * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), write this down for the **_TPF-KCVM-MYSQLPASS_** setting value.

        ```sh
        mysql mysql
        DELETE FROM user WHERE user='root' AND host!='localhost';
        SET PASSWORD FOR 'root'@'localhost' = PASSWORD('TPF-KCVM-MYSQLPASS');
        UPDATE user SET user='tpfadmin' WHERE user='root' AND host='localhost';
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
    * Find this section:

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
        <datasource jndi-name="java:jboss/datasources/KeycloakDS" pool-name="KeycloakDS" enabled="true" use-java-context="true">`
        ```

      * Modify the next two lines to read:

          ```xml
          <connection-url>jdbc:mysql://localhost/keycloak</connection-url>
          <driver>mysql</driver>
          ```

      * Immediately under that there is a `<security>` section then two lines for user-name and password.
        * Modify these to reflect our modified MySQL user/password:
          * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), use the value for the **_TPF-KCVM-MYSQLPASS_** setting.

            ```xml
            <user-name>tpfadmin</user-name>
            <password>TPF-KCVM-MYSQLPASS</password>
            ```

  * Change the network address
    * Edit the file /opt/keycloak/standalone/configuration/standalone.xml
      * Find this line (NOT the management line!):

          ```xml
          <inet-address value="${jboss.bind.address:127.0.0.1}"/>
          ```

      * And change `127.0.0.1` to `0.0.0.0`.
  * Set up SSL for HTTPS
    * Generate the self-signed certificate:
      * Do this from the Keycloak distribution top directory.

          ```sh
          keytool -genkey -alias localhost -keyalg RSA -keystore keycloak.jks -validity 10950
          ```

          * Answer the questions with the following data:
            * For the keystore password, create a password.  Then enter it again.
              * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), write this down for the **_TPF-KCVM-KCKEYSTOREPASS_** setting value.
            * What is your first and last name?
              * This is the FQDN of the machine, i.e.,: keycloak.theplatformframework.com
            * What is the name of your organizational unit?
              * `Keycloak`
            * What is the name of your organization?
              * Your company name or your name if that is not applicable
                * *This can, of course, be made up.*
            * For City/State/Country either enter the address data for your company (or you) or make it up.
            * It will then show you a string which includes your data and ask if this is correct, type `yes` and press ENTER.
            * Press ENTER when it asks for the key password.
    * Move the created keystore to the standalone/configuration directory of the Keycloak distribution.

        ```sh
        mv keycloak.jks /opt/keycloak/standalone/configuration
        ```

    * Edit the file */opt/keycloak/standalone/configuration/standalone.xml*
      * Search for the first instance of `<security-realms>` and add the following directly below it (above whatever line was under it):
        * Ensure to replace *TPF-KCVM-KCKEYSTOREPASS* below with the key store pass set up above when we generated the keystore.
        * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), use the value for the **_TPF-KCVM-KCKEYSTOREPASS_** setting.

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

    * Edit the file */opt/keycloak/standalone/configuration/keycloak-server.json*
      * Find the section `connectionsHttpClient` and add the following lines under the default line:
        * ⚠ NOTE:  You must also add a comma at the end of the default line since this is a **JSON-formatted** file and we're adding stuff to an existing item.
        * ⚠ NOTE:  The final line (client-key-password) does NOT have a comma!
        * ⚠ NOTE:  Ensure to replace the value of TPF-KCVM-KCKEYSTOREPASS!
          * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), use the value for the **_TPF-KCVM-KCKEYSTOREPASS_** setting.

            ```json
            "client-keystore": "${jboss.home.dir}/standalone/configuration/keycloak.jks",
            "client-keystore-password": "TPF-KCVM-KCKEYSTOREPASS",
            "client-key-password": "TPF-KCVM-KCKEYSTOREPASS"
            ```

          * So the whole section should look something like this (with *TPF-KCVM-KCKEYSTOREPASS* replaced of course):

            ```json
            "connectionsHttpClient": {
                "default": {},
                "client-keystore": "${jboss.home.dir}/standalone/configuration/keycloak.jks",
                "client-keystore-password": "TPF-KCVM-KCKEYSTOREPASS",
                "client-key-password": "TPF-KCVM-KCKEYSTOREPASS"
            },
            ```

  * Add firewall rules for Keycloak HTTPS interface (8443)

      ```sh
      firewall-cmd --add-port 8443/tcp
      firewall-cmd --add-port 8443/tcp --permanent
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
        * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), write this down for the **_TPF-KCVM-KCADMINPASS_** setting value.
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
      * We will refer to this as TPF-KCVM-KCREALM
        * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), write this down for the **_TPF-KCVM-KCREALM_** setting value.
      * ⚠ NOTE: This is an extremely important setting.  Please give it some thought.
      * ⚠ NOTE: This is a string.  It can be anything, not sure of length or case sensitivity.
      * ⚠ NOTE: Keep it *short* and *to the point*!
      * If you're just doing testing, you can simply use `TPF` (case sensitive!).
    * Click the *Create* button.
    * You should now be at a screen which is titled after the name of your realm.
    * Here you may enter values for *Display name* and *HTML Display name*, or you can leave them blank.  
      * This is an opportunity to make the name a  little more descriptive.
    * Click the *Login* tab near the top
      * In the *Require SSL* drop-down box, select the *all requests* option.
      * Click the *Save* button.
    * Click the *Keys* tab near the top.
      * Click the *Generate new keys* button near the middle.
      * When it asks if you are sure, select *Generate Keys*.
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

    * Fix */etc/keycloak* file ownership/group

        ```sh
        chown -R keycloak.keycloak /opt/keycloak*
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
            * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), this is the **_TPF-KCVM-KCREALM_** setting value.
    * You can now log in using the *tpf* user we created for this realm.  You will be asked to create a new  password since we only assigned a temporary password.
      * Upon login you may see a page stating *Forbidden* and *You don't have access to the requested resource.*.  This is OK.  Normally users wouldn't log in via this page directly except to modify their own settings.  This can be done by clicking the user icon in the upper-right hand corner of the screen then selecting *Manage account*.
      * To log out, clicking the user icon in the upper-right hand corner of the screen then selecting *Sign Out*.
        * If there is no user icon, it may instead just read *Sign Out*.

[Return to TOC](#toc)


<a name="tpfkc_autostart"/>
### Enable VM autostart on boot and crash

Because this VM is custom we need a custom way to have it automatically start on boot, restart automatically on failure/crash, and shutdown properly.  We can achieve this via *systemd*.  

* In a terminal in *dom0*, create a file named `/usr/lib/systemd/system/tpf-keycloak-hvm.service` with the following contents:

      ```
      [Unit]
      # This needs to be started after lightdm AND it also needs to require lightdm so it shuts down before lightdm exits.  Otherwise shutdown/reboot will hang.
      Description=Start/stop the tpf-keycloak HVM
      After=lightdm.service
      Requires=lightdm.service

      [Service]
      Type=simple
      # We need to set a DISPLAY or the HVM won't show up on the GUI.
      Environment=DISPLAY=:0
      ExecStart=/bin/qvm-start tpf-keycloak
      ExecStop=/bin/qvm-shutdown tpf-keycloak --force --wait --wait-time=30
      Restart=always
      RestartSec=5
      # We are monitoring the PID of the following process/file, NOT the status of the qvm-start process itself.
      PIDFile=/var/run/qubes/qubesdb.tpf-keycloak.pid

      [Install]
      WantedBy=graphical.target
      ```

* Then enable this service using this command:

      ```sh
      systemctl enable tpf-keycloak-hvm
      ```

* Now you can now use the following *systemd* commands to start, stop, or restart this VM.  Additionally, it will now automatically start on boot and shutdown properly before shutdown/reboot.

      ```sh
      systemctl start tpf-keycloak-hvm
      systemctl stop tpf-keycloak-hvm
      systemctl restart tpf-keycloak-hvm
      ```

[Return to TOC](#toc)


<a name="tpfkc_proxy"/>
### Set up proxy VM for access to Keycloak

* Log into the *tpf-proxy* VM and su to the root user.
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
      ProxyPass /auth/ https://keycloak.theplatformframework.com/                          
      ProxyPassReverse /auth/ https://keycloak.theplatformframework.com/                   
      ServerName keycloak.theplatformframework.com                                    
                                                                                
      RequestHeader set X-Forwarded-Proto "https"                                     
                                                                                
      RewriteEngine on                                                                
      RewriteCond %{SERVER_NAME} =keycloak.theplatformframework.com                   
      RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI}[END,QSA,R=permanent]         
                                                                                
      RewriteEngine on                                                                
      RewriteRule ^(.*) - [E=CLIENT_IP:%{REMOTE_ADDR},L]                              
      RequestHeader set X-Forwarded-For %{CLIENT_IP}e                                 
      ```

* We need to edit some *ModSecurity* rules to allow for issues with *Keycloak*.
  * ⛔⚠ **_IMPORTANT NOTE!_** If you do not edit these rules you **will** have issues!
  * Edit the file */etc/httpd/crs/owasp-modsecurity-crs/base_rules/modsecurity_crs_20_protocol_violations.conf*
    * Search for the text `950109`.
    * Comment out that rule.  You must comment out the line which contains `950109` as well as the line above it.
      * It should end up looking something like this:

          ```
          #SecRule ARGS "\%((?!$|\W)|[0-9a-fA-F]{2}|u[0-9a-fA-F]{4})" \              
          #        "phase:2,rev:'2',ver:'OWASP_CRS/2.2.9',maturity:'6',accuracy:'8',t:none,block,msg:'Multiple URL Encoding Detected',id:'950109',tag:'OWASP_CRS/PROTOCOL_VIOLATION/EVASION',severity:'4',setvar:'tx.msg=%{rule.msg}',setvar:tx.anomaly_score=+%{tx.warning_anomaly_score},setvar:tx.%{rule.id}-OWASP_CRS/PROTOCOL_VIOLATION/EVASION-%{matched_var_name}=%{matched_var}"
          ```

  * Edit the file */etc/httpd/crs/owasp-modsecurity-crs/base_rules/modsecurity_crs_41_xss_attacks.conf*
    * Search for the text `973302`
    * Comment out that rule.  You must comment out the line which contains `973302` as well as the line above it.
      * It should end up looking something like this:

          ```
          #SecRule REQUEST_COOKIES|!REQUEST_COOKIES:/__utm/|!REQUEST_COOKIES:/_pk_ref/|REQUEST_COOKIES_NAMES|ARGS_NAMES|ARGS|XML:/* ".+application/x-shockwave-flash|image/svg\+xml|text/(css|html|ecmascript|javascript|vbscript|x-(javascript|scriptlet|vbscript)).+" \
          #"phase:2,rev:'2',ver:'OWASP_CRS/2.2.9',maturity:'8',accuracy:'8',id:'973302',capture,t:none,t:htmlEntityDecode,t:lowercase,block,msg:'XSS Attack Detected',logdata:'Matched Data: %{TX.0} found within %{MATCHED_VAR_NAME}: %{MATCHED_VAR}',tag:'OWASP_CRS/WEB_ATTACK/XSS',tag:'WASCTC/WASC-8',tag:'WASCTC/WASC-22',tag:'OWASP_TOP_10/A2',tag:'OWASP_AppSensor/IE1',tag:'PCI/6.5.1',setvar:'tx.msg=%{rule.msg}',setvar:tx.xss_score=+%{tx.critical_anomaly_score},setvar:tx.anomaly_score=+%{tx.critical_anomaly_score},setvar:tx.%{rule.id}-OWASP_CRS/WEB_ATTACK/XSS-%{matched_var_name}=%{tx.0}"
          ```

  * Edit the file */etc/httpd/crs/owasp-modsecurity-crs/base_rules/modsecurity_crs_41_sql_injection_attacks.conf*
    * Search for the text `981172`
    * Comment out that rule as well as the one below it.  
      * It should end up looking something like this:

          ```
          #SecRule REQUEST_COOKIES|!REQUEST_COOKIES:/__utm/|!REQUEST_COOKIES:/_pk_ref/|!REQUEST_COOKIES:/__utm/|!REQUEST_COOKIES:/_pk_ref/|REQUEST_COOKIES_NAMES "([\~\!\@\#\$\%\^\&\*\(\)\-\+\=\{\}\[\]\|\:\;\"\'\´\’\‘\`\<\>].*?){8,}" "phase:2,t:none,t:urlDecodeUni,block,id:'981172',rev:'2',ver:'OWASP_CRS/2.2.9',maturity:'9',accuracy:'8',msg:'Restricted SQL Character Anomaly Detection Alert - Total # of special characters exceeded',capture,logdata:'Matched Data: %{TX.1} found within %{MATCHED_VAR_NAME}: %{MATCHED_VAR}',tag:'OWASP_CRS/WEB_ATTACK/SQL_INJECTION',setvar:tx.anomaly_score=+%{tx.warning_anomaly_score},setvar:tx.sql_injection_score=+1,setvar:'tx.msg=%{rule.msg}',setvar:tx.%{rule.id}-OWASP_CRS/WEB_ATTACK/RESTRICTED_SQLI_CHARS-%{matched_var_name}=%{tx.0}"
                                                                                
          #SecRule ARGS_NAMES|ARGS|XML:/* "([\~\!\@\#\$\%\^\&\*\(\)\-\+\=\{\}\[\]\|\:\;\"\'\´\’\‘\`\<\>].*?){5,}" "phase:2,t:none,t:urlDecodeUni,block,id:'981173',rev:'2',ver:'OWASP_CRS/2.2.9',maturity:'9',accuracy:'8',msg:'Restricted SQL Character Anomaly Detection Alert - Total # of special characters exceeded',capture,logdata:'Matched Data: %{TX.1} found within %{MATCHED_VAR_NAME}: %{MATCHED_VAR}',tag:'OWASP_CRS/WEB_ATTACK/SQL_INJECTION',setvar:tx.anomaly_score=+%{tx.warning_anomaly_score},setvar:tx.sql_injection_score=+1,setvar:'tx.msg=%{rule.msg}',setvar:tx.%{rule.id}-OWASP_CRS/WEB_ATTACK/RESTRICTED_SQLI_CHARS-%{matched_var_name}=%{tx.0}"
          ```

    * Search for the text `981231`
    * Comment out that rule as well as the one below it.  
      * It should end up looking something like this:

          ```
          #SecRule REQUEST_COOKIES|!REQUEST_COOKIES:/__utm/|!REQUEST_COOKIES:/_pk_ref/|REQUEST_COOKIES_NAMES|ARGS_NAMES|ARGS|XML:/* "(/\*!?|\*/|[';]--|--[\s\r\n\v\f]|(?:--[^-]*?-)|([^\-&])#.*?[\s\r\n\v\f]|;?\\x00)" "phase:2,rev:'2',ver:'OWASP_CRS/2.2.9',maturity:'8',accuracy:'8',id:'981231',t:none,t:urlDecodeUni,block,msg:'SQL Comment Sequence Detected.',severity:'2',capture,logdata:'Matched Data: %{TX.0} found within %{MATCHED_VAR_NAME}: %{MATCHED_VAR}',tag:'OWASP_CRS/WEB_ATTACK/SQL_INJECTION',tag:'WASCTC/WASC-19',tag:'OWASP_TOP_10/A1',tag:'OWASP_AppSensor/CIE1',tag:'PCI/6.5.2',setvar:tx.anomaly_score=+%{tx.critical_anomaly_score},setvar:tx.sql_injection_score=+1,setvar:'tx.msg=%{rule.msg}',setvar:tx.%{rule.id}-OWASP_CRS/WEB_ATTACK/SQL_INJECTION-%{matched_var_name}=%{tx.0}"
          ```

    * Search for the text `981231`
    * Comment out that rule.
      * It should end up looking something like this:

          ```
          #SecRule REQUEST_COOKIES|!REQUEST_COOKIES:/__utm/|!REQUEST_COOKIES:/_pk_ref/|REQUEST_COOKIES_NAMES|ARGS_NAMES|ARGS|XML:/* "(?i:(?:[\"'`´’‘]\s*?(x?or|div|like|between|and)\s*?[\"'`´’‘]?\d)|(?:\\\\x(?:23|27|3d))|(?:^.?[\"'`´’‘]$)|(?:(?:^[\"'`´’‘\\\\]*?(?:[\d\"'`´’‘]+|[^\"'`´’‘]+[\"'`´’‘]))+\s*?(?:n?and|x?x?or|div|like|between|and|not|\|\||\&\&)\s*?[\w\"'`´’‘][+&!@(),.-])|(?:[^\w\s]\w+\s*?[|-]\s*?[\"'`´’‘]\s*?\w)|(?:@\w+\s+(and|x?or|div|like|between|and)\s*?[\"'`´’‘\d]+)|(?:@[\w-]+\s(and|x?or|div|like|between|and)\s*?[^\w\s])|(?:[^\w\s:]\s*?\d\W+[^\w\s]\s*?[\"'`´’‘].)|(?:\Winformation_schema|table_name\W))" "phase:2,capture,t:none,t:urlDecodeUni,block,msg:'Detects classic SQL injection probings 1/2',id:'981242',tag:'OWASP_CRS/WEB_ATTACK/SQL_INJECTION',logdata:'Matched Data: %{TX.0} found within %{MATCHED_VAR_NAME}: %{MATCHED_VAR}',severity:'2',setvar:'tx.msg=%{rule.id}-%{rule.msg}',setvar:tx.sql_injection_score=+1,setvar:tx.anomaly_score=+%{tx.critical_anomaly_score},setvar:'tx.%{tx.msg}-OWASP_CRS/WEB_ATTACK/SQLI-%{matched_var_name}=%{tx.0}'"
          ```

* Edit the file */etc/httpd/crs/owasp-modsecurity-crs/base_rules/modsecurity_crs_30_http_policy.conf*
    * Search for the text `960032`
    * Comment out that rule. 
      * It should end up looking something like this:

          ```
          # SecRule REQUEST_METHOD "!@within %{tx.allowed_methods}" "phase:1,t:none,block,msg:'Method is not allowed by policy',severity:'2',rev:'2',ver:'OWASP_CRS/2.2.9',maturity:'9',accuracy:'9',id:'960032',tag:'OWASP_CRS/POLICY/METHOD_NOT_ALLOWED',tag:'WASCTC/WASC-15',tag:'OWASP_TOP_10/A6',tag:'OWASP_AppSensor/RE1',tag:'PCI/12.1',logdata:'%{matched_var}',setvar:'tx.msg=%{rule.msg}',setvar:tx.anomaly_score=+%{tx.warning_anomaly_score},setvar:tx.%{rule.id}-OWASP_CRS/POLICY/METHOD_NOT_ALLOWED-%{matched_var_name}=%{matched_var}"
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
      * Log into the Keycloak *TPF* realm (or whatever you named your realm) via this URL: `https://proxy/auth/admin/TPF/console`
        * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), write this down for the **_TPF-KCVM-KCREALM_** setting value.
        * ⚠ NOTE!  After logging in you may see a *Forbidden* message within the Keycloak page.  This is OK so long as the Keycloak header appears on top and you have the ability to log out in the upper-right hand corner.
      * Log out.
    * If you did not receive any apache errors then you have been successful and are now able to access Keycloak through the use of Apache and *mod_proxy* / *ModSecurity*! 
 
[Return to TOC](#toc)

<a name="tpftest"/>
## Create TPF TestProject VM

📌⛔⚠ **_IMPORTANT NOTE!_ This entire section, and all sub-sections (for _TPF TestProject VM_), are not yet complete!**

[Return to TOC](#toc)


<a name="tpftest_clone"/>
### Clone stock CentOS HVM to new TPF TestProject VM

📌⛔⚠ **_IMPORTANT NOTE!_ This entire section, and all sub-sections (for _TPF TestProject VM_), are not yet complete!**

* From a terminal in *Dom0*:
  * Clone the new HVM named *tpf-test* from *tpf-stock_centos_7*

      ```sh
      qvm-clone tpf-stock_centos_7 tpf-test
      ```

  * Set the HVM's firewall to *tpf-firewall* and set the HVM label.

      ```sh
      qvm-prefs -s tpf-test netvm tpf-firewall
      qvm-prefs -s tpf-test label gray
      ```

  * Get the IP address for the new VM:

      ```sh
      qvm-ls -n tpf-test
      ```

    * The IP address is in the *ip* column
      * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), write this down for the **_TPF-TESTVM-IP_** setting value.
  * Start the HVM manually (unless you are going to reboot)

      ```sh
      qvm-start tpf-test
      ```

[Return to TOC](#toc)


<a name="tpftest_net"/>
### Configure networking / hostname / hosts

📌⛔⚠ **_IMPORTANT NOTE!_ This entire section, and all sub-sections (for _TPF TestProject VM_), are not yet complete!**

* From within the HVM, log in as the *root* user and perform the following operations.
  * Change the user passwords
    * Because we just cloned the *stock CentOS 7 HVM*, The *root* and *tpf* user passwords are the same as those used in that HVM (*stock CentOS 7 HVM*).
      * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), these are the values for the **_TPF-STOCKVM-ROOTPASS_** and **_TPF-STOCKVM-TPFPASS_** settings.
    * Change these passwords:
      * `passwd root`
        * ⛔⚠ **_IMPORTANT NOTE!_ DO NOT USE THE SAME PASSWORDS!  Each and every VM password should be unique.  Use established best practices here.**
        * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), write this down for the **_TPF-TESTVM-ROOTPASS_** setting value.
      * `passwd tpf`
        * ⛔⚠ **_IMPORTANT NOTE!_ DO NOT USE THE SAME PASSWORDS!  Each and every VM password should be unique.  Use established best practices here.**
        * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), write this down for the **_TPF-TESTVM-TPFPASS_** setting value.
  * Change the hostname
    * Run the `nmtui` command.  Choose the option to *Set system hostname*.
      * Set the hostname to *test.theplatformframework.com*
  * Change the IP address
    * Run the `nmtui` command again.  Choose the option to *Edit a connection*. 
      * Choose the connection *eth0* and then *Edit...*.
      * Change the IP address to the address we found above.  
        * In *IPv4 CONFIGURATION* in *Addresses*
          * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), use the value for the **_TPF-TESTVM-IP_** setting.
          * ⚠ *Ensure to append `/32` to the end of the IP Address!*
            * ⛔ NOT `/24`, otherwise Qubes networking will have issues!
        * The other information should remain the same.
  * Update the */etc/hosts* file
    * Edit the */etc/hosts* file
      * Change the line for *stock.theplatformframework.com*
        * Change the hostname from *stock* to *test* (should be done twice on that line, for each instance of the hostname *stock*).
        * Change the IP address to what we just set up.
      * Also add a new line for *proxy.theplatformframework.com*
        * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), use the value for the **_TPF-PROXYVM-IP_** setting.

          ```
          TPF-PROXYVM-IP  proxy.theplatformframework.com proxy
          ```

* Now reboot the TestProject HVM.  
  * ⚠ Qubes doesn't actually allow VMs to be automatically rebooted, so just shut it down, then you'll have to start it again manually.

[Return to TOC](#toc)


<a name="tpftest_worknet"/>
### Enable networking between *tpf-test*, *tpf-work*, *tpf-proxy* and *tpf-keycloak*.

Just like we did previously with *tpf-stock_centos_7* we're going to enable *tpf-work*, *tpf-proxy*, and *tpf-keycloak* to talk to *tpf-test*.

* Start a new terminal in *tpf-firewall*.
* Edit the file */rw/config/qubes-firewall-user-script*
  * Add the following rules:
    * Don't forget to replace the values for **TPF-WORKVM-IP**, **TPF-PROXYVM-IP**, **TPF-KCVM-IP**, and **TPF-TESTVM-IP** below!
        * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), these are the **_TPF-WORKVM-IP_**, **TPF-PROXYVM-IP**, **TPF-KCVM-IP** AND **TPF-TESTVM-IP** setting values.

        ```sh
        # Allow tpf-work and tpf-test to talk to each other.
        iptables -I FORWARD 2 -s TPF-WORKVM-IP -d TPF-TESTVM-IP -j ACCEPT
        iptables -I FORWARD 2 -s TPF-TESTVM-IP -d TPF-WORKVM-IP -j ACCEPT
        # Allow tpf-proxy and tpf-test to talk to each other.
        iptables -I FORWARD 2 -s TPF-PROXYVM-IP -d TPF-TESTVM-IP -j ACCEPT
        iptables -I FORWARD 2 -s TPF-TESTVM-IP -d TPF-PROXYVM-IP -j ACCEPT
        # Allow tpf-keycloak and tpf-test to talk to each other.
        iptables -I FORWARD 2 -s TPF-KCVM-IP -d TPF-TESTVM-IP -j ACCEPT
        iptables -I FORWARD 2 -s TPF-TESTVM-IP -d TPF-KCVM-IP -j ACCEPT
        ```

* Now run the */rw/config/qubes-firewall-user-script* script to enable the rules right now for the current session, as this file only runs on bootup.

    ```sh
    sudo /rw/config/qubes-firewall-user-script
    ```

* The *tpf-work* VM and *tpf-keycloak*, *tpf-proxy*, and *tpf-test* HVMs should now to be able to talk to each other.
* Next we want to add a hostname entry in */etc/hosts* on *tpf-work* for *tpf-test*.
  * From a terminal in *tpf-work* edit the */etc/hosts* file.
    * Add a line like the following:
      * Don't forget to replace the value for **TPF-TESTVM-IP** below!
        * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), this is the **_TPF-TESTVM-IP** setting value.

        ```
        TPF-TESTVM-IP  test.theplatformframework.com test
        ```

* Now we need to do the same thing in */etc/hosts* on *tpf-proxy* for *tpf-test*.
  * From a terminal in *tpf-proxy* edit the */etc/hosts* file.
    * Add a line like the following:
      * Don't forget to replace the value for **TPF-TESTVM-IP** below!
        * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), this is the **_TPF-TESTVM-IP** setting value.

        ```
        TPF-TESTVM-IP  test.theplatformframework.com test
        ```

* Now we need to do the same thing in */etc/hosts* on *tpf-keycloak* for *tpf-test*.
  * From a terminal in *tpf-keycloak* edit the */etc/hosts* file.
    * Add a line like the following:
      * Don't forget to replace the value for **TPF-TESTVM-IP** below!
        * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), this is the **_TPF-TESTVM-IP** setting value.

        ```
        TPF-TESTVM-IP  test.theplatformframework.com test
        ```

[Return to TOC](#toc)


<a name="tpftest_autostart"/>
### Enable VM autostart on boot and crash

Because this VM is custom we need a custom way to have it automatically start on boot, restart automatically on failure/crash, and shutdown properly.  We can achieve this via *systemd*.  

* In a terminal in *dom0*, create a file named `/usr/lib/systemd/system/tpf-test-hvm.service` with the following contents:

      ```
      [Unit]
      # This needs to be started after lightdm AND it also needs to require lightdm so it shuts down before lightdm exits.  Otherwise shutdown/reboot will hang.
      Description=Start/stop the tpf-test HVM
      After=lightdm.service
      Requires=lightdm.service

      [Service]
      Type=simple
      # We need to set a DISPLAY or the HVM won't show up on the GUI.
      Environment=DISPLAY=:0
      ExecStart=/bin/qvm-start tpf-test
      ExecStop=/bin/qvm-shutdown tpf-test --force --wait --wait-time=30
      Restart=always
      RestartSec=5
      # We are monitoring the PID of the following process/file, NOT the status of the qvm-start process itself.
      PIDFile=/var/run/qubes/qubesdb.tpf-test.pid

      [Install]
      WantedBy=graphical.target
      ```

* Then enable this service using this command:

      ```sh
      systemctl enable tpf-test-hvm
      ```

* Now you can now use the following *systemd* commands to start, stop, or restart this VM.  Additionally, it will now automatically start on boot and shutdown properly before shutdown/reboot.

      ```sh
      systemctl start tpf-test-hvm
      systemctl stop tpf-test-hvm
      systemctl restart tpf-test-hvm
      ```

[Return to TOC](#toc)


<a name="tpftestapp"/>
## Create test web app

Now, finally, we're might get to do something fun.  We're going to tie everything together and create a sample app which ties into Keycloak and can be accessed via the proxy.  

[Return to TOC](#toc)


<a name="tpftestapp_rpms"/>
### Install Apache & PHP

  * Open a terminal in the *tpf-test* VM.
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

  * Install PHP5.6 for CentOS 7
    * This requires the addition of the [*IUS* Repo](https://www.iuscommunity.org)

      ```sh
      yum -y install https://centos7.iuscommunity.org/ius-release.rpm
      yum -y install php56u php56u-cli php56u-json
      ```

  * Restart the Apache web server.

      ```sh
      systemctl restart httpd
      ```

[Return to TOC](#toc)


<a name="tpftestapp_proxy"/>
### Configure proxy to access test web app

* Let's create a simple *Hello World* PHP app on *tpf-test*.
  * Create a new directory named */var/www/html/testapp*

      ```sh
      mkdir /var/www/html/testapp
      ```

  * Now create a PHP script named */var/www/html/testapp/index.php* and add the following contents:

      ```php
      <?php

      echo "Hello world!";
      ```

* Now open a web browser in the *tpf-work* VM and make sure our test PHP app works when accessed directly on the *tpf-test* VM...
  * Use this URL:  `https://test/testapp/index.php`
  * You should see `Hello world!` on the screen.
    * ⛔ **If this does NOT work, you MUST fix the issue before continuing!**
* Next we want to modify the proxy to enable access to the test web app.
  * Open a terminal in the *tpf-proxy* VM.
  * Edit the file */etc/httpd/conf.d/reverse-proxy.conf*
    * Find these lines:

        ```
        ProxyPass /auth/ https://keycloak.theplatformframework.com/auth/                
        ProxyPassReverse /auth/ https://keycloak.theplatformframework.com/auth/         
        ```

    * Add these lines below the above lines.

        ```
        ProxyPass /testapp https://test.theplatformframework.com/testapp              
        ProxyPassReverse /testapp https://test.theplatformframework.com/testapp       
        ```

  * Restart Apache.

        ```sh
        systemctl restart httpd
        ```
* Go back to the web browser in the *tpf-work* VM and make sure our test PHP app works when accessed via the proxy...
  * Use this URL:  `https://proxy/testapp`
  * You should see `Hello world!` on the screen.
    * ⛔ **If this does NOT work, you MUST fix the issue before continuing!**

[Return to TOC](#toc)


<a name="tpftestapp_kcclient"/>
### Create a new client in Keycloak for our test web app

* Now open a web browser in the *tpf-work* VM.
  * Go to the Keycloak admin login via the proxy VM and log in as the *admin* user.
    * Use this URL: `https://proxy/auth/admin/`
  * On the left-hand side under *Configure*, click on *Clients*.
  * Click on the *Create* button in the upper-right hand corner.
  * In the *Client ID* field, enter `testapp`. and click the *Save* button.
  * In the drop-down box for *Access Type*, choose `confidential`.
  * In the *Valid Redirect URIs* field, enter `https://proxy/testapp`
  * Click the *Save* button at the bottom.
  * Click the *Credentials* tab.
  * Note the value in the *Secret* field.  We will need to copy and paste this in a bit, so leave this browser open here.
* Next we need to create our app.
  * Open a terminal to the *tpf-test* VM.
  * We need the *php-jwt* package.
  
      ```sh
      cd /var/www/html/testapp
      wget https://github.com/firebase/php-jwt/archive/master.zip
      unzip master.zip
      mv php-jwt-master/src/* .
      ```

  * Now get the *php-jwt_keycloak_example.php* GitHub gist.

      ```sh
      wget https://gist.githubusercontent.com/JoeThielen/25d91b26e559b39c6d94cae16de0236b/raw/3959cbbc69f106e83e1f419c8c720e5ffed32a1e/php-jwt_keycloak_example.php
      ```

**_TO BE CONTINUED..._**

[Return to TOC](#toc)


<a name="othervms"/>
## Other / Optional VMs

* [LDAP/Red Hat 389 Directory Server](Installing-Red-Hat-389-Directory-Server-(DS389)-on-CentOS-7-(1511)-Minimal)

[Return to TOC](#toc)