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

* From within the HVM, log in as the *root* user and perform the following operations.
  * Make sure the system is updated
    * `yum update`
  * Install & configure mariadb (mysql) and the JDBC driver

      ```sh
      yum install mariadb mariadb-server mysql-connector-java
      systemctl start mariadb
      systemctl enable mariadb
      ```

  * Remove extra *MySQL* root users and change root user password:
    * Replace *TPF-KCVM-MYSQLPASS* below with the new password you want.

        ```sh
        mysql mysql
        DELETE FROM user WHERE user='root' AND host!='localhost';
        SET PASSWORD FOR 'root'@'localhost' = PASSWORD('TPF-KCVM-MYSQLPASS');
        UPDATE user SET user='tpfadmin' WHERE user='root' AND host='localhost';
        FLUSH PRIVILEGES;
        CREATE DATABASE keycloak;
        quit
        ```

    * When you want to access MySQL in the future, you must do so like this:
      * When it asks for the password you must enter the NEWPASSWORD you set up above.

          ```sh
          mysql -u tpfadmin -p
          ```

  * Download and install Java JRE (from Oracle) x86
    * Testing done with did jre-8u101-linux-x64.rpm
    * 📌 **_??? - need information here_**
  * Obtain Keycloak STANDALONE distribution file
    * 📌 **_??? - need information here_**
  * Untar the distribution file into /opt
    * Create link to /opt/keycloak
      * `ln -s /opt/keycloak* /opt/keycloak`
  * Go into the Keycloak distribution directory
      * `cd /opt/keycloak`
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
    * `cd /opt/keycloak`
  * Edit the *file /opt/keycloak/standalone/configuration/standalone.xml*
    * Find this section:

        ```xml
        <drivers>
            <driver name="h2" module="com.h2database.h2">
                <xa-datasource-class>org.h2.jdbcx.JdbcDataSource</xa-datasource-class>
            </driver>
        ```

    * Between `<drivers>` and `<driver>` add this:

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
          <driver>mysql</driver>`
          ```

      * Immediately under that there is a <security> section then two lines for user-name and password.
        * Modify these to reflect our modified MySQL user/password:

            ```xml
            <user-name>tpfadmin</user-name>
            <password>TPF-KCVM-MYSQLPASS</password>
            ```

  * Change the network address
    * Edit the file /opt/keycloak/standalone/configuration/standalone.xml
      * Find this line (NOT the management line!):
        * `<inet-address value="${jboss.bind.address:127.0.0.1}"/>`
      * And change 127.0.0.1 to the network IP of the macine.
  * Set up SSL for HTTPS
    * Generate the self-signed certificate:
      * Do this from the Keycloak distribution top directory.

          ```sh
          keytool -genkey -alias localhost -keyalg RSA -keystore keycloak.jks -validity 10950
          ```

          * Answer the questions with the following data:
            * For the keystore password, create a password.  Then enter it again.
              * We will refer to this as NEWKEYSTOREPASS
            * What is your first and last name?
              * This is the FQDN of the machine, i.e.,: keycloak.theplatformframework.com
            * What is the name of your organizational unit?
              * `Keycloak`
            * What is the name of your organization?
              * Your company name or your name if that is not applicable
                * *This can, of course, be made up.*
            * For City/State/Country either enter the address data for your company (or you) or make it up.
            * It will then show you a string which includes your data and ask if this is correct, type yes and press ENTER.
            * Press ENTER when it asks for the key password.
    * Move the created keystore to the standalone/configuration directory of the Keycloak distribution.
      * `mv keycloak.jks /opt/keycloak/standalone/configuration`
    * Edit the file */opt/keycloak/standalone/configuration/standalone.xml*
      * Search for the first instance of `<security-realms>` and add the following directly below it (above whatever line was under it):
        * Ensure to replace NEWKEYSTOREPASS below with the key store pass set up above when we generated the keystore.

            ```xml
            <security-realm name="UndertowRealm">
                <server-identities>
                    <ssl>
                        <keystore path="keycloak.jks" relative-to="jboss.server.config.dir" keystore-password="NEWKEYSTOREPASS" />
                    </ssl>
                </server-identities>
            </security-realm>
            ```

      * Now search for `default-server`.  Directly below that line, above the `http-listener` line, add this line:
        * `<https-listener name="https" socket-binding="https" security-realm="UndertowRealm"/>`
    * Edit the file standalone/configuration/keycloak-server.json
      * Find the section `connectionsHttpClient` and add the following lines under the default line:
        * ⚠ NOTE:  You must also add a comma at the end of the default line since this is a **JSON-formatted** file and we're adding stuff to an existing item.
        * ⚠ NOTE:  The final line (client-key-password) does NOT have a comma!
        * ⚠ NOTE:  Ensure to replace the value of NEWKEYSTOREPASS!

            ```json
            "client-keystore": "${jboss.home.dir}/standalone/configuration/keycloak.jks",
            "client-keystore-password": "NEWKEYSTOREPASS",
            "client-key-password": "NEWKEYSTOREPASS"
            ```
  * Add firewall rules for Keycloak HTTPS interface (8443)
    * `firewall-cmd --add-port 8443/tcp`
    * `firewall-cmd --add-port 8443/tcp --permanent`
  * Boot the server

      ```sh
      /opt/keycloak/bin/standalone.sh
      ```

      * This will show a bunch of items and finally should let you know on which IP and port it's listening.
        * ⛔ If you see any RED errors, they MUST be fixed before continuing!!!
      * If the server started successfully, you should be able to access it via the URL `https://HOSTNAME:8443`
        * 📌 This needs to be changed for Qubes, since it will not be accessible via the outside world...
      * If you get to the page and it complains about needing an admin user, THIS IS GOOD.  Continue reading instructions...
  * Stop the server
    * Press CTRL-C on the terminal running the server and it will stop.
  * Add the admin user
    * `/opt/keycloak/bin/add-user-keycloak.sh -r master --user admin -p NEWKCADMINPASSWORD`
      * NEWKCADMINPASSWORD is the new admin user password.
        * ⚠ NOTE:  Do NOT use the add-user.sh script!
  * Boot the server again

      ```sh
      /opt/keycloak/bin/standalone.sh
      ```

* Now, via a web browser...
  * 📌 This needs to be changed for Qubes, since it will not be accessible via the outside world...
  * You should now be able to go to the URL `https://HOSTNAME:8443` again, and it should no longer complain about the admin user.
  * Click on the Administrative Console link.
    * Log in using the admin user and NEWKCADMINPASSWORD we just created.
  * Add a new realm / initial setup.
    * In the admin console, hover the mouse over the left-most instance of the word Master (in the left-hand side gray section, not on the right-hand side white section).
    * A button should pop up which reads Add realm.  Click it.
      * This may ask you to log in again, for security.
    * You should now be at a screen titled Add realm.
    * In the Name field, enter a name for the realm.
      * We will refer to this as REALMNAME
      * This is a string.  It can be anything, not sure of length or case sensitivity.
      * This is an extremely important setting.  Please give it some thought.
      * Keep it short and to the point!
    * Click the Create button.
    * You should now be at a screen which is titled after the name of your realm.
    * Here you may enter values for Display name and HTML Display name, or you can leave them blank.  
      * This is an opportunity to make the name a  little more descriptive.
    * Click the Login tab near the top
      * In the Require SSL drop-down box, select the all requests option.
      * Click the Save button.
    * Click the Keys tab near the top.
      * Click the read Generate new keys button near the middle.
      * When it asks if you are sure, select Generate Keys.
    * Click the Cache tab near the top.
      * For each of the items on this page click the Clear button to the right of them.
    * Click the Email tab near the top.
      * Set up the an e-mail address/login for this Keycloak server to use when sending e-mails.
      * If using gmail:
        * Host: smtp.gmail.com
        * Port: 587
        * From:  The Gmail e-mail address
        * Enable StartTLS: ON
        * Enable Authentication: ON
        * Enter username (Gmail e-mail address, again)
        * Enter password (Gmail password for this Gmail e-mail)
        * Click the Save button.
* Back in the Keycloak HVM command-line terminal...
  * Restart the Keycloak server
    * Press CTRL-C on the terminal in the HVM from which the server was launched.
  * Boot the server again

      ```sh
      /opt/keycloak/bin/standalone.sh
      ```

  * ⚠ NOTE: You can now access the realm-specific login page via this URL:
    * https://HOSTNAME:8443/auth/admin/REALMNAME/console
  * Create SystemD control files so Keycloak starts as a service
    * Create keycloak user and group

        ```sh
        groupadd -r keycloak
        useradd -r -g keycloak -d /opt/keycloak -s /sbin/nologin keycloak
        ```

    * Fix /etc/keycloak file ownership/group

        ```sh
        chown -R keycloak.keycloak /opt/keycloak*
        ```

    * Configure systemd
      * Two of these files need every instance of (lower-case ONLY) "wildfly" replaced with "keycloak"
        * This is to help differentiate a Keycloak server instance from another instance of an app using the WildFly server environment.

          ```sh
          mkdir /etc/keycloak
          cp /opt/keycloak/docs/contrib/scripts/systemd/wildfly.conf > /etc/keycloak/keycloak.conf
          sed 's/wildfly/keycloak/g' /opt/keycloak/docs/contrib/scripts/systemd/wildfly.service /etc/systemd/system/keycloak.service
          sed 's/wildfly/keycloak/g' /opt/keycloak/docs/contrib/scripts/systemd/launch.sh > /opt/keycloak/bin/launch.sh
          chmod +x /opt/keycloak/bin/launch.sh
          ```

    * Enable & start the keycloak service


systemctl enable keycloak.service
systemctl start keycloak.service

	* 
		* Ensure keycloak is now running (i.e., access it via browser at the URL listed previously)
		* If it is not running, try these troubleshooting tips:
		* 
			* run "journalctl -xe" to see if there is anything helpful in there.
			* Edit /opt/keycloak/bin/launch.sh

			* 
				* On the line where standalone.sh is run append the following:
				* 
					* 1>/tmp/keycloak1.txt 2>/tmp/keycloak2.txt


				* Then restart the service.  The output of the Wildfly(Keycloak) server should be in the above two files.






To enable persistent logging of events:

By default, events like login/logout are not recorded permanently by Keycloak.  This can easily be done via this process:

	* Log into the admin console via:
	* 
		* https://HOSTNAME:8443/auth

	* Click on Events under Manage on the left-hand side menu.
	* Click the Config tab near the top.

	* Under Login Events Settings set Save Events to ON.
	* Under Admin Events Settings set Save Events to ON.
	* Click the Save button in the lower-right hand corner
	* Keycloak will now save a history of these events.

	* 
		* The event record can be found by clicking Events under Manage on the left-hand side menu.
		* 
			* NOTE!  It will only save FUTURE events starting from the moment you clicked the Save button above!





To enable self user registration and/or e-mail verification:

	* Log into the admin console via:
	* 
		* https://HOSTNAME:8443/auth

	* Click on the Login tab near the top
	* 
		* If you wish to have user self-registration, set User registrtion to ON.
		* If you wish to enable e-mail verification of e-mail addresses, set Verify email to ON.



Setting up a client which can be accessed via CURL ("Direct Grant API"):

Helpful info from:
https://github.com/wpic/sample-keycloak-getting-token
http://www.apiman.io/blog/gateway/security/oauth2/keycloak/authentication/authorization/1.2.x/2016/01/22/keycloak-oauth2-redux.html

	* Log into the admin console via:
	* 
		* https://HOSTNAME:8443/auth

	* On the left-hand side click Clients
	* On the right-hand side click the Create button
	* 
		* Set Client ID to kctest1
		* Ensure Client Protocol is set to openid-connect
		* Click the Save button
		* Now you are shown the settings tab for the new client.
		* 
			* Ensure Enabled is ON

			* Ensure Client Protocol is openid-connect
			* Set Access Type to confidential.
			* 
				* This should change a number of settings.

			* Set the Valid Redirect URIs field to some URL... can be Google for test purposes.

			* Click the Save button.

		* Get the secret
		* 
			* Click on the Credentials tab near the top
			* The Secret is located in the Secret field.



	* The following curl command should work as long as you have a valid user:
	* 
		* curl --insecure --data "grant_type=password&client_id=kctest1&username=USERNAME&password=PASSWORD&client_secret=SECRET" https://HOSTNAME:8443/auth/realms/REALMNAME/protocol/openid-connect/token
		* This will work too:
		* 
			* curl --insecure -X POST https://HOSTNAME:8443/auth/realms/REALMNAME/protocol/openid-connect/token -H "Content-Type: application/x-www-form-urlencoded" -d "username=USERNAME" -d "password=PASSWORD" -d "grant_type=password" -d "client_id=kctest1" -d "client_secret=SECRET"

		* NOTE:  The output of these is JSON and can be piped through the jq program to make the output easier to read!
		* 
			* i.e.:
			* 
				* curl .... | jq



		* Either of the above will return a JSON string.  The access_token is a signed OpenID Connect JSON Web Token (JWT).  You can decode this via the jwt.io website, in the Debugger section.  Copy and paste the value of the access_token string there.  It will show the payload data, which includes roles and whatnot.



Using Keycloak OpenID-Connect "Authorization Flow":

Helpful info from:
http://connect2id.com/learn/openid-connect
http://openid.net/specs/openid-connect-core-1_0.html


	* Create a client named demotest in Keycloak.  
	* 
		* Ensure the Client Protocol is openid-connect.
		* Ensure Access Type is confidential.
		* Ensure Standard Flow Enabled is ON.
		* 
			* As opposed to Implicit Flow which is a little different.

		* Set Valid Redirect URIs to https://HOSTNAME/demotest/index.php
		* 
			* Where HOSTNAME is the hostname of the server running the demo app.
			* This is a security feature.  It limits someone from using your login form to redirect to a different site/page.
			* We do not necessarily need to specify index.php here, we could just use an asterisk.  The asterisk means anything in/under the demotest directory is OK.  However, restricting it may help security in case a malicious script gets uploaded.

		* Set Web Origins to https://HOSTNAME/demotest/index.php
		* 
			* This is also a security feature, as it requires all incoming requests for this client to come from a certain URL.
			* We do not necessarily need to specify index.php here, we could just use an asterisk.  The asterisk means anything in/under the demotest directory is OK.  However, restricting it may help security in case a malicious script gets uploaded.


	* On the server where the demo app will go, create the simple test page.
	* 
		* Create a directory in the web root folder named demotest.
		* 
			* This directory must be named the same thing we specified for Valid Redirect URIs and Web Origins above, otherwise the flow will not work.

		* In the demotest directory create the demo page as an index file (index.php).
		* 
			* In the demo page, the first thing we want to test for is the presence of the "code" variable in the request URL.
			* 
				* In PHP this is $_REQUEST['code'].  

			* If this does not exist, then we want to forward the user via meta refresh (???  what about header location specification?) to the following URL:



https://HOSTNAME1:8443/auth/realms/REALMNAME/protocol/openid-connect/auth?response_type=code&scope=openid&client_id=CLIENTID&state=STATE&redirect_uri=REDIRECTURI

	* 
		* 
			* 
				* Where:
				* 
					* https://HOSTNAME1:8443/auth/realms/REALMNAME/protocol/openid-connect/auth  is the Authorization endpoint as specified by the OpenID-Connect provider (Keycloak, in this case). 
					* HOSTNAME1 is the Keycloak server hostname.
					* REALMNAME is the Keycloak realm name.
					* CLIENTID is the Keycloak client ID.  
					* 
						* In this case it's demotest

					* STATE is a unique ID which we invent and will be fed back to us after user login, simply as a way to verify that when the user gets redirected back to us, it actually was a request from us.
					* 
						* This can simply be a random number or string.
						* Typically, we'd need a way to remember this value.  But for our demotest, we're just going to send it in this request, but not check it after login.

					* REDIRECTURI this is where we want to go after we log in on the Keycloak server.
					* 
						* This should be the same as Valid Redirect URIs above.
						* 
							* NOTE:  Since we used an asterisk in Valid Redirect URIs above, it can be anything in/under the demotest directory.  

						* In our case, this should be the URL of our demo page (https://HOSTNAME2/demotest)


				* This should look something like:




https://HOSTNAME1:8443/auth/realms/REALMNAME/protocol/openid-connect/auth?response_type=code&scope=openid&client_id=demotest&state=STATE&redirect_uri=https://HOSTNAME2:8443/demotest/index.php

	* 
		* 
			* 
				* 
					* Where:
					* 
						* HOSTNAME1 is the Keycloak server.
						* REALMNAME is the Keycloak realm name.
						* STATE is a random number/string.  This can be a UUID or anything.
						* HOSTNAME2 is the server our demotest app is on.



			* If the "code" variable DOES exist,
			* 
				* We need to double-check that "state" is also passed and is valid. 
				* 
					* If not, we need to error and stop/exit the process (flow).
					* 
						* i.e., display an error and/or re-start the process.
						* 
							* Keep in mind if there is a setup issue, this may cause an infinite loop!


					* In this example we're not validating that "state" is what we actually sent, we just want to test for it's presence. 


			* Next, we're going to do step 2 of the OpenID-Connect flow, which is to create a "back-channel" between the demotest app server and the Keycloak server, and exchange the code we just received for a token.  
			* 
				* This is done to both authenticate the client app (demotest) AND prevent the client (browser) from directly receiving the tokens / information.
				* For the purposes of our demo, we can simply use curl via a PHP exec() call.  
				* 
					* THIS IS NOT SECURE, THIS IS ONLY USED TO DEMONSTRATE THE CONNECTION!

				* The URL we need to access is the Keycloak OpenID-Connect token endpoint.
				* The CURL call should look something like this:




curl -s --insecure --data "client_id=CLIENTID&client_secret=CLIENTSECRET&grant_type=authorization_code&code=CODE&redirect_uri=REDIRECTURI" https://HOSTNAME1:8443/auth/realms/REALMNAME/protocol/openid-connect/token

	* 
		* 
			* 
				* 
					* Where:
					* 
						* CLIENTID is the Keycloak client ID.  
						* 
							* In this case it's demotest

						* CLIENTSECRET is the client secret.
						* 
							* This can be found in the Keycloak admin site under the Credentials tab for the client.

						* CODE is the contents of the "code" variable that was passed back to us from the previous step.
						* REDIRECTURI is only specified here for security.  Because we're making a curl call, we're not actually being redirected anywhere.  But this is required by the OpenID-Connect server, possibly as an additional security measure.
						* HOSTNAME1 is the Keycloak server.
						* REALMNAME is the Keycloak realm name.


				* If the CURL call is completed successfully, then it should return a JSON Web Token (JWT) which contains the ID token, an access token and an optional refresh token.









[Return to TOC](#toc)