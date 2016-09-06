
***
⚠ **_IMPORTANT NOTE!_ These instructions are currently in _DRAFT_ form.  These may change significantly until they are stabilized.**
***

This guide can be used with *TPF [track0](track0)* or *TPF [track1](track1)*.

Why would you want to install an LDAP server if we're already using *FreeIPA* and/or *Keycloak*?  For many cases, *FreeIPA* or *Keycloak* are used for *Identity Management (IdM)*, which, usually boils down to system users.  But what if you want a separate LDAP directory for your own purposes?  Especially one which is not publicly accessible.  Additionally, we may want to do some heavily custom development.

*LDAP* can be a very strange experience for someone new and unfamiliar with it.  If you are just trying to get it installed, running, and in a usable state, these instructions can help.  However, before any sort of production use, it is advised that some studying is in order, as forethought should be used when planning for an LDAP install.  There are many settings which need to be made initially that will be much much harder (or impossible) to make if you get too far ahead!




<a name="toc"/>
## Table of Contents (TOC)
* [Settings Cheat Sheet](#settings_cheat_sheet)
* [Create LDAP VM](#tpfldap)
  * [Clone stock CentOS HVM to new TPF LDAP VM](#tpfldap_clone)
  * [Configure networking / hostname / hosts](#tpfldap_net)
  * [Set up Red Hat 389 Directory Server (LDAP)](#tpfldap_ldap)
  * [Adding TPF-specific recommended changes to the LDAP server](#tpfldap_tpf)


<a name="settings_cheat_sheet"/>
## Settings Cheat Sheet

It deserves to be said that writing down passwords can create a security issue.  **Ensure you keep this information in a safe place!**

| Setting Name | Description | Setting Value |
| ------------ | ----------- | ---------------------------------------------------- |
| **TPF-LDAPVM-IP** | TPF LDAP VM IP ||
| **TPF-LDAPVM-ROOTPASS** | TPF LDAP VM Root Password ||
| **TPF-LDAPVM-TPFPASS** | TPF LDAP VM TPF User Password ||
| **TPF-LDAPVM-LDAPADMINPASS** | TPF LDAP VM ldapadmin User Password ||
| **TPF-LDAPVM-LDAPDOMAIN** | TPF LDAP VM LDAP Domain ||
| **TPF-LDAPVM-LDAPCONFIGDIRADMINPASS** | TPF LDAP VM LDAP Config Directory Admin user password||
| **TPF-LDAPVM-LDAPSUFFIX** | TPF LDAP VM LDAP Suffix||
| **TPF-LDAPVM-LDAPDIRADMINPASS** | TPF LDAP VM LDAP Directory Manager password||
| **TPF-LDAPVM-LDAPSERVERADMINPASS** | TPF LDAP VM LDAP Server Admin password||
| **TPF-LDAPVM-CAPEMPASS** | TPF LDAP VM Certificate Authority (CA) PEM pass phrase||
| **TPF-LDAPVM-SECDEVICEPASS** | TPF LDAP VM LDAP Server Security Device password||
| **TPF-LDAPVM-CSRTOKENPASS** | TPF LDAP VM LDAP Server TLS/HTTPS Certificate Signing Request Token password||

[Return to TOC](#toc)


<a name="tpfldap"/>
## Create LDAP VM

📌⛔⚠ **_IMPORTANT NOTE!_ This entire section (for _TPF LDAP VM_), have not yet been fully verified with Qubes**

[Return to TOC](#toc)


<a name="tpfldap_clone"/>
### Clone stock CentOS HVM to new TPF LDAP VM

* From a terminal in *Dom0*:
  * Clone the new HVM named *tpf-ldap* from *tpf-stock_centos_7*

      ```sh
      qvm-clone tpf-stock_centos_7 tpf-ldap
      ```

  * Set the HVM's firewall to *tpf-firewall* and set the HVM label.

      ```sh
      qvm-prefs -s tpf-ldap netvm tpf-firewall
      qvm-prefs -s tpf-ldap label gray
      ```

  * Set the HVM to automatically start when Qubes boots up

      ```sh
      qvm-prefs -s tpf-ldap autostart true
      ```

  * Get the IP address for the new VM:

      ```sh
      qvm-ls -n tpf-ldap
      ```

    * The IP address is in the *ip* column
      * 📝 If you're using the settings cheat sheet, write this down for the **_TPF-LDAPVM-IP_** setting value.
  * Start the HVM manually (unless you are going to reboot)

      ```sh
      qvm-start tpf-ldap
      ```

[Return to TOC](#toc)


<a name="tpfldap_net"/>
### Configure networking / hostname / hosts

* From within the HVM, log in as the *root* user and perform the following operations.
  * Change the user passwords
    * Because we just cloned the *stock CentOS 7 HVM*, The *root* and *tpf* user passwords are the same as those used in that HVM (*stock CentOS 7 HVM*).
      * 📝 If you're using the settings, these are the values for the **_TPF-STOCKVM-ROOTPASS_** and **_TPF-STOCKVM-TPFPASS_** settings.
    * Change these passwords:
      * `passwd root`
        * ⛔⚠ **_IMPORTANT NOTE!_ DO NOT USE THE SAME PASSWORDS!  Each and every VM password should be unique.  Use established best practices here.**
        * 📝 If you're using the settings cheat sheet, write this down for the **_TPF-LDAPVM-ROOTPASS_** setting value.
      * `passwd tpf`
        * ⛔⚠ **_IMPORTANT NOTE!_ DO NOT USE THE SAME PASSWORDS!  Each and every VM password should be unique.  Use established best practices here.**
        * 📝 If you're using the settings cheat sheet, write this down for the **_TPF-LDAPVM-TPFPASS_** setting value.
  * Change the hostname
    * Run the `nmtui` command.  Choose the option to *Set system hostname*.
      * Set the hostname to *ldap.theplatformframework.com*
  * Change the IP address
    * Run the `nmtui` command again.  Choose the option to *Edit a connection*. 
      * Choose the connection *eth0* and then *Edit...*.
      * Change the IP address to the address we found above.  
        * In *IPv4 CONFIGURATION* in *Addresses*
          * 📝 If you're using the settings cheat sheet, use the value for the **_TPF-LDAPVM-IP_** setting.
          * ⚠ *Ensure to append `/32` to the end of the IP Address!*
            * ⛔ NOT `/24`, otherwise Qubes networking will have issues!
        * The other information should remain the same.
  * Update the */etc/hosts* file
    * Edit the */etc/hosts* file
      * Change the line for *stock.theplatformframework.com*
        * Change the hostname from *stock* to *ldap* (should be done twice on that line, for each instance of the hostname *stock*).
        * Change the IP address to what we just set up.
* Now reboot the ldap HVM.  
  * ⚠ Qubes doesn't actually allow VMs to be automatically rebooted, so just shut it down, then you'll have to start it again manually.

[Return to TOC](#toc)


<a name="tpfldap_ldap"/>
### Set up Red Hat 389 Directory Server (LDAP)

* **_NOTE:_** This section is for setting up a *generic*, non-customized, LDAP server.  The sections following this one will add *TPF*-specific recommended changes.  If you do not wish to use the *TPF*-specific changes and just use the *generic* LDAP server, then don't follow the additional sections.

* **_NOTE:_** Helpful information taken from: http://www.unixmen.com/install-and-configure-ldap-server-in-centos-7/


* From within the HVM, log in as the *root* user and perform the following operations.
  * Make sure the system is updated

      ```sh
      yum -y update
      ```

* Before we start installing the software, we need to make some performance and security modifications:
  * Edit */etc/sysctl.conf*, add this at the bottom of the file:

      ```
      net.ipv4.tcp_keepalive_time = 300
      net.ipv4.ip_local_port_range = 1024 65000
      fs.file-max = 64000
      ```

  * Edit */etc/security/limits.conf*, add this at the bottom of the file:

      ```
      *               soft     nofile          8192   
      *               hard     nofile          8192
      ```

  * Edit */etc/profile*, add this at the bottom of the file:

      ```sh
      ulimit -n 8192
      ```

  * Edit */etc/pam.d/login*, add this at the bottom of the file:

      ```
      session    required     /lib/security/pam_limits.so
      ```

  * Now reboot the LDAP HVM.  
    * ⚠ Qubes doesn't actually allow VMs to be automatically rebooted, so just shut it down, then you'll have to start it again manually.

* Create a user named *ldapadmin* and give it a password.
  * ⛔⚠ **_IMPORTANT NOTE!_ DO NOT USE THE SAME PASSWORDS!  Each and every VM password should be unique.  Use established best practices here.**
  * 📝 If you're using the settings cheat sheet, write this down for the **_TPF-LDAPVM-LDAPADMINPASS_** setting value.

      ```sh
      useradd ldapadmin
      passwd ldapadmin
      ```
* Install the Red Hat 389 Directory Server software and other necessary packages.

    ```sh
    yum install -y 389-ds-base idm-console-framework 389-adminutil 389-admin 389-admin-console 389-console 389-ds-console openldap-clients 
    ```

* Next we're going to run the LDAP configuration script.  This script asks a lot of questions.  So instead of running it manually, we're going to put the answers to all the questions in a file, then have it use that file for configuration.
  * Create a file named */root/ldap.inf* with the following contents:
    * ⛔⚠ **_IMPORTANT NOTE!_** This file will contain sensitive information like passwords.  Ensure you do not create this file in a public area!  We will be deleting this file when we are done!

      ```
      [General]
      FullMachineName= ldap.theplatformframework.com
      SuiteSpotUserID= ldapadmin
      SuiteSpotGroup= ldapadmin
      AdminDomain= TPF-LDAPVM-LDAPDOMAIN
      ConfigDirectoryAdminID= admin
      ConfigDirectoryAdminPwd= TPF-LDAPVM-LDAPCONFIGDIRADMINPASS
      ConfigDirectoryLdapURL= ldap://ldap.theplatformframework.com:389/o=NetscapeRoot

      [slapd]
      SlapdConfigForMC= Yes
      UseExistingMC= No
      ServerPort= 389
      ServerIdentifier= dir
      Suffix= TPF-LDAPVM-LDAPSUFFIX
      RootDN= cn=Directory Manager
      RootDNPwd= TPF-LDAPVM-LDAPDIRADMINPASS

      [admin]
      Port= 9830
      ServerIpAddress= TPF-LDAPVM-IP
      ServerAdminID= admin
      ServerAdminPwd= TPF-LDAPVM-LDAPSERVERADMINPASS
      ```

    * ⚠ **Lots of important notes here:**
      * 📝 If you're using the settings cheat sheet, write the appropriate values down for the appropriate settings!
      * For these instructions so far, we've always used *theplatformframework.com* domain for our examples.  If you're setting this up for production use, you should replace every instance of this with your own (whether real or made-up).
      * Speaking of which, **TPF-LDAPVM-LDAPDOMAIN** is the domain to set up.  If you're using our examples, then just use `theplatformframework.com`.
      * **TPF-LDAPVM-LDAPCONFIGDIRADMINPASS** is the configuration directory administrators password, This is the ID typically used to log in to the console.
      * **TPF-LDAPVM-LDAPSUFFIX** is what is known as the *LDAP suffix*.  This takes the form of:
        * *dc=theplatformframework,dc=com*
        * This is basically your domain name, broken down into individual components.  
          * ⚠ **THIS IS THE DOMAIN PORTION OF THE _Fully Qualified Domain Name_ ONLY!  NOT THE HOST NAME!**
        * If your domain name is example.org, then the suffix should be: 
          * *dc=example,dc=org*
      * **TPF-LDAPVM-LDAPDIRADMINPASS** is the password for the directory manager.   This is an actual high-level LDAP user login.
      * **TPF-LDAPVM-IP** is the LDAP server IP address for this machine.
      * **TPF-LDAPVM-LDAPSERVERADMINPASS** is the password for the *Administration Server*.  This is a separate web app which is used for administrating the LDAP server.
  * When you are sure all the settings in your *ldap.inf* file are good, you can proceed with running the installation script...

    ```sh
    setup-ds-admin.pl --silent --file=/root/ldap.inf
    ```

    * This should not taken long.  
    * ⛔ If any errors are displayed, they should be dealt with before continuing!
  * ⛔⚠ **_IMPORTANT NOTE!_** This contains sensitive information, like passwords.  **DELETE THE FILE NOW!**

    ```sh
    \rm -f /root/ldap.info
    ```

* Now enable and start the LDAP services (both LDAP server and the LDAP administration server).

    ```sh
    systemctl start dirsrv.target
    systemctl enable dirsrv.target
    systemctl start dirsrv-admin
    systemctl enable dirsrv-admin
    ```
* Next, run a test to ensure the LDAP server is running and was set up properly.
  * This will return everything in the LDAP tree, it may be a lot.  This is good.
    * ⛔ If only a couple of lines are returned, or there is an error, further investigation may be necessary!
  * Remember to replace **TPF-LDAPVM-LDAPSUFFIX** with your LDAP suffix as set above.

    ```sh
    ldapsearch -x -b "TPF-LDAPVM-LDAPSUFFIX"
    ```

* Open ports on the firewall...

    ```sh
    firewall-cmd --add-port=389/tcp --permanent
    firewall-cmd --add-port=389/tcp
    firewall-cmd --add-port=636/tcp --permanent
    firewall-cmd --add-port=636/tcp
    firewall-cmd --add-port=9830/tcp --permanent
    firewall-cmd --add-port=9830/tcp
    ```

* Next we need to set up SSL/HTTPS encryption for the **Directory Server**.
  * * **_NOTE:_** Helpful information taken from: http://blog.zwiegnet.com/linux-server/configure-tlsssl-389-directory-server-centos/
  * Run these commands:

      ```sh
      cd /etc/pki/CA
      touch index.txt
      echo '01' > serial
      echo '01' > crlnumber
      openssl req -new -x509 -extensions v3_ca -keyout private/ca-cert.key -out certs/ca-cert.crt -days 3650
      ```

  * It will first ask for the PEM pass phrase, make up a password here.
      * 📝 If you're using the settings cheat sheet, write this down for the **_TPF-LDAPVM-CAPEMPASS_** setting value.
  * Fill out the remaining questions.  For *Common Name*, enter the host name of the LDAP server.
    * i.e., `ldap.theplatformframework.com`
  * Fix the permissions on the private key.

      ```sh
      chmod 400 private/ca-cert.key
      ```

  * Edit the */etc/pki/tls/openssl.cnf* file.
    * Find the section labeled `[ policy_match ]`
    * Set the following values as such:

        ```
        countryName     = optional
        stateOrProvinceName = optional
        organizationName    = optional
        organizationalUnitName  = optional
        ```

* The next thing we need to do is to log into the *389 Management Console*.  This is a Linux GUI application.  In order to run it we need to be running a GUI Desktop.  This does not need to be on the LDAP server itself, if we're logged in remotely via SSH and have *X forwarding* set up properly, that will work too.
  * 📌 These instructions needs to be fixed for Qubes.

    ```sh
    389-console
    ```

  * Log in using the following information:
    * Username: `admin`
    * Password as set in **TPF-LDAPVM-LDAPSERVERADMINPASS**
    * URL:  `http://**TPF-LDAPVM-IP**:9830`
  * On the left-hand side, under the drop-down box which reads *Default View*, it should show your LDAP domain name, and then under that the LDAP servers hostname.  
  * To the left of the LDAP servers hostname is an expand icon (*a plus sign inside of a box*), click it.
  * Next it will show *Server Group* under that.  If the expand icon is not already clicked next to it, do so.
  * Click on *Directory Server*
  * Click the *Open* button to the right.
  * Click *Manage Certificates*
  * Now create a password for the *Security Device*
    * 📝 If you're using the settings cheat sheet, write this down for the **_TPF-LDAPVM-ASSECDEVICEPASS_** setting value.
  * Click the *Request* button near the bottom of the window.
  * Click the *Next* button in the bottom-right hand side of the window.
  * You are now going to fill out the options just like you did above for the Certificate Authority (CA):
    * For *Server name*, that's the host name of the LDAP server we set up previously.
      * i.e., `ldap.theplatformframework.com`
  * Click the *Next* button in the bottom-right hand side of the window.
  * For *Key and Signing Info*, click the *Next* button in the bottom-right hand side of the window.
  * On the *Token Password* screen, enter a password for this *certificate signing request (CSR)*.
    * 📝 If you're using the settings cheat sheet, write this down for the **_TPF-LDAPVM-CSRTOKENPASS_** setting value.
  * Click the *Save to file* button.  
    * Save it to the */root* directory and name the file with the hostname of the of the LDAP server and append *.csr* to the end of the file name.
    * i.e., `ldap.theplatformframework.com.csr`
    * Click the *Save* button.
  * Click the *Done* button.
  * Close the *389 Management Console* (all windows).
* Switch back to the command-line terminal on the LDAP HVM.
* Now we need to use our *Certificate Authority (CA)* we set up earlier to sign the *Certificate Signing Request (CSR)* file which will finally generate a TLS certificate for use with HTTPS.
  * Move the *CSR* file to the */etc/pki/CA/crl* directory.

      ```sh
      mv /root/ldap.theplatformframework.com.csr /etc/pki/CA/crl
      ```

  * Run the command to actually sign the request.  
    * The *.csr* file name below should match the file we just moved above.
    * The *.crt* file below in the */etc/pki/CA/newcerts/* directory should match the file name above, but instead of a *.csr* extension we want a *.crt* extension.

      ```sh
      openssl ca -in /etc/pki/CA/crl/ldap.theplatformframework.com.csr -out /etc/pki/CA/newcerts/ldap.theplatformframework.com.crt  -keyfile /etc/pki/CA/private/ca-cert.key -cert /etc/pki/CA/certs/ca-cert.crt -days 3650
      ```

    * You will be asked for the CA pass phrase.
      * 📝 If you're using the settings cheat sheet, this is the value for the **_TPF-LDAPVM-CAPEMPASS_** setting.
    * Press `y` and ENTER when asked to sign the certificate.
    * Press `y` and ENTER when asked to commit.
    * If it completed successfully, you should see the messages *Write out database with 1 new entries* and *Data Base Updated*.  
      * ⛔ If you get an error or do not see these results, you may need to try the certificate signing process again!
* Next we need to run the *389 Management Console* again like we did previously.
  * We need to import the certificates we just created.
    * First is the Certificate Authority public key cert.
      * Log in using the following information:
        * Username: `admin`
        * Password as set in **TPF-LDAPVM-LDAPSERVERADMINPASS**
        * URL:  `http://**TPF-LDAPVM-IP**:9830`
      * On the left-hand side, under the drop-down box which reads *Default View*, it should show your LDAP domain name, and then under that the LDAP servers hostname.  
      * To the left of the LDAP servers hostname is an expand icon (*a plus sign inside of a box*), click it.
      * Next it will show *Server Group* under that.  If the expand icon is not already clicked next to it, do so.
      * Click on *Directory Server*
      * Click the *Open* button to the right.
      * Click *Manage Certificates*
      * Click the *CA Certs* tab at the top.
      * Click the *Install* button on the bottom-right.
      * Click the option for *In this local file*
      * Click the *Browse* button to the right.
      * The file we're looking for is */etc/pki/CA/certs/ca-cert.crt*, this is one of the files we created above in the CSR signing process.  
        * Find it (or type in the location) and click the *Open* button.
        * Click the *Next* button.
      * For *Certificate Information*, click the *Next* button on the bottom-right.
      * For *Certificate Type*, click the *Next* button on the bottom-right.
      * For *Intended Purpose*, click the *Done* button on the bottom-right.
    * Next we need to import the server cert.
      * Click the *Server Certs* tab at the top.
      * Click the *Install* button on the bottom-right.
      * Click the option for *In this local file*
      * Click the *Browse* button to the right.
      * The file we're looking for is */etc/pki/CA/newcerts/ldap.theplatformframework.com.crt*, this is one of the files we created above in the CSR signing process.  If you named your file something different, adapt it here.
        * Find it (or type in the location) and click the *Open* button.
        * Click the *Next* button.
      * For *Certificate Information*, click the *Next* button on the bottom-right.
      * For *Certificate Type*, click the *Next* button on the bottom-right.
      * For *Token Password*, in the *Enter the password to access the token* field, you must enter the password specified earlier for the *certificate signing request (CSR)*.
        * 📝 If you're using the settings cheat sheet, this is the value for the **_TPF-LDAPVM-CSRTOKENPASS_** setting.
      * Click the *Done* button.
      * Click the *Close* button.
  * The certificates should now be installed. 
  * Next we need to enable the use of encryption via our new certificate.
    * Click the *Configuration* tab near the top.
    * Click the *Encryption* tab
    * Check the checkbox for *Enable SSL for this server*
    * Check the checkbox for *Use this cipher family: RSA*
    * In the *Client Authentication* section check the checkbox for *Use SSL in Console*.
    * Click the *Save* button on the bottom-right.
    * A pop-up box should note success.
      * Click the *OK* button.
    * A bunch of other messages may pop up as well, click the *OK* button on each.
    * Close the *389 Management Console*
  * Now we need to put our *Security Device* password into a place where the LDAP Administration Server can find and use it.
  * Create a file named */etc/dirsrv/slapd-dir/pin.txt* and put the following contents into it.
    * Ensure to replace the value of **TPF-LDAPVM-SECDEVICEPASS** below.

      ```
      Internal (Software) Token:TPF-LDAPVM-SECDEVICEPASS
      ```

  * Make sure the file has the right permissions...

      ```sh
      chown ldapadmin:ldapadmin /etc/dirsrv/slapd-dir/pin.txt    
      chmod 400 /etc/dirsrv/slapd-dir/pin.txt    
      ```  

 * Restart the admin server

        ```sh
        systemctl restart dirsrv.target
        ```

    * ⛔ If there was an error, you'll need to figure out what happened and fix it.
      * Helpful info may be found in the */var/log/dirsrv/slapd-dir/errors*

***
⛔ **_IMPORTANT NOTE:_  The following process is NOT recommended and may cause issues due to:**
* Admin serv & Dir serv can't import the same cert, they want their own CSR generated & signed
  * At least, this is the issue when using the 389-console management program... maybe there is a way to do it manually...?
* CA can't issue two certs for the same CommonName... i.e., the same hostname.
  * Well, it can, if we wipe it's memory after the cert creation... however, then 389-console complains about having two certs with the same serial #s...
***

* **OPTIONAL PROCESS:** We can also set up SSL/HTTPS encryption for the **Administration Server** web app.
  * This process is nearly the same with only some small differences.
  * First we need to clear the Certificate Authority of the cert info that we just created.
    * Why?  Because we're about to create another certificate with the same "Common Name" (host name), and the CA doesn't like that.
    * Issue these commands:

        ```sh
        \rm -f /etc/pki/CA/index.txt*
        touch /etc/pki/CA/index.txt
        echo '01' > serial
        \rm -f /etc/pki/CA/crl/ldap*.csr
        \rm -f /etc/pki/CA/newcerts/ldap*.crt
        ```
  * Now follow the same directions as done previously for the *Directory Server*, except:
    * In the *389 Management Console*, don't click on *Directory Server* click on *Administration Server* each time.
    * When finished importing all certs, we're not going to touch the */etc/dirsrv/slapd-dir/pin.txt* file, we're going to follow a different process:
      * Create a file named */etc/dirsrv/admin-serv/password.conf* and put the following contents into it.
        * Ensure to replace the value of **TPF-LDAPVM-SECDEVICEPASS** below.

          ```
          internal:TPF-LDAPVM-SECDEVICEPASS
          ```

      * Make sure the file has the right permissions...

          ```sh
          chown ldapadmin:ldapadmin /etc/dirsrv/admin-serv/password.conf    
          chmod 400 /etc/dirsrv/admin-serv/password.conf    
          ```  

      * Edit the file */etc/dirsrv/admin-serv/nss.conf*
        * Find this line: 

            ```
            NSSPassPhraseDialog  builtin
            ```

        * And change it to:

            ```
            NSSPassPhraseDialog  file:/etc/dirsrv/admin-serv/password.conf
            ```

      * Restart the admin server

            ```sh
            systemctl restart dirsrv-admin
            ```

        * ⛔ If there was an error, you'll need to figure out what happened and fix it.
          * Helpful info may be found in the */var/log/dirsrv/admin-serv/error*
  * The next time you log into the *389 Management Console*, you'll need to change the *Administration URL* to use *https* instead of just *http*!

***
** END OPTIONAL PROCESS... **
***

* We can now test to see if LDAP SSL requests work.
  * Before we do so, we must configure the LDAP client so it knows it can use SSL.
    * Edit the file `/etc/openldap/ldap.conf` and add these lines to the end of the file:

        ```
        ssl             start_tls
        TLS_REQCERT     allow
        ```

  * Now run this command to test the request via LDAP SSL:

    ```sh
    ldapsearch -H ldaps://localhost:636 -x -D "cn=Directory Manager" -b "TPF-LDAPVM-LDAPSUFFIX" -W
    ```

    * Remember to replace **TPF-LDAPVM-LDAPSUFFIX** with your LDAP suffix as set above.    
    * This should ask you to `Enter LDAP Password`, this is where you use the *LDAP Directory Manager* password.
      * 📝 If you're using the settings cheat sheet, this is the value for the **_TPF-LDAPVM-LDAPDIRADMINPASS_** setting.
      * This will return everything in the LDAP tree, it may be a lot.  This is good.
        * ⛔ If only a couple of lines are returned, or there is an error, further investigation may be necessary!

[Return to TOC](#toc)


<a name="tpfldap_tpf"/>
### Adding TPF-specific recommended changes to the LDAP server

* **_NOTE:_** This section is for adding *TPF*-specific recommended changes.  If you do not wish to use the *TPF*-specific changes and just use the *generic* LDAP server, then don't follow this section!

* Turn off non-SSL ports in firewall, as well as admin server access.

    ```sh
    firewall-cmd --remove-port=389/tcp --permanent
    firewall-cmd --remove-port=389/tcp
    firewall-cmd --remove-port=9830/tcp --permanent
    firewall-cmd --remove-port=9830/tcp
    ```

  * Now we can only access LDAP via port *636* which is the SSL encrypted port. 
* *Disable anonymous bind*  This means we don't wish to allow anyone to access our LDAP tree without using a username/password.
  * * **_NOTE:_** Helpful information taken from: http://blog.zwiegnet.com/linux-server/disabling-anonymous-bind-389-directory-server/
  * Create a file named */root/ldap.diff* with the following contents:

      ```ldif
      dn: cn=config
      changetype: modify
      replace: nsslapd-allow-anonymous-access
      nsslapd-allow-anonymous-access: rootdse
      ```

  * Now run this command to feed the above *LDIF* file to the *LDAP* server.

      ```sh
      ldapmodify -x -D "cn=Directory Manager" -W -f /root/ldap.ldif
      ```

    * This should ask you to `Enter LDAP Password`, this is where you use the *LDAP Directory Manager* password.
    * It should return something like: *modifying entry "cn=config"*
  * Now restart the LDAP server.

      ```sh
      systemctl start dirsrv.target
      ```

  * Ensure the following command *FAILS* with an error message *Anonymous access is not allowed*:

      ```sh
      ldapsearch -x
      ```

  * Ensure this command works, when using a specified username and entering the correct password:

    ```sh
    ldapsearch -H ldaps://localhost:636 -x -D "cn=Directory Manager" -b "TPF-LDAPVM-LDAPSUFFIX" -W
    ```

    * Remember to replace **TPF-LDAPVM-LDAPSUFFIX** with your LDAP suffix as set above.    
    * This should ask you to `Enter LDAP Password`, this is where you use the *LDAP Directory Manager* password.
      * 📝 If you're using the settings cheat sheet, this is the value for the **_TPF-LDAPVM-LDAPDIRADMINPASS_** setting.
      * This will return everything in the LDAP tree, it may be a lot.  This is good.
  * Next we need to run the *389 Management Console* and change our username...

    ```sh
    389-console
    ```

    * Change the UserID to:
      * `uid=admin,ou=Administrators,ou=TopologyManagement,o=NetscapeRoot`
    * Use the password as set in **TPF-LDAPVM-LDAPSERVERADMINPASS**
  * If logged in successfully, it will remember the new username next time so you don't need to re-enter it.
  * Close the *389 Management Console*.
* Delete default installed LDAP groups.
  * Next let's remove all the groups that come predefined in our LDAP server, so we can make room for our own.
  * There are two ways we can do this, via the *389 Management Console* GUI, or via CLI.  Both options are outlined here to give usage examples.
    * Via *389 Management Console* GUI.
      * Start the *389 Management Console* and log in as outlined above previously.
      * Click the *Users and Groups* tab near the top.
      * Click the *Advanced* button to the right of the search box.
      * In the *Search* drop-down select *Groups* and click the *Search* button to the right.
      * Click the *Close* button in the bottom-left hand corner.
      * We should now be presented with a list of the LDAP groups.
      * For each one:
        * Right-click on it.
        * Choose the *Delete* option.
        * When it asks *are you sure* click the *Yes* button.
      * When finished close the *389 Management Console* app.
    * Via the CLI:
      * First get a list of all groups:

          ```sh
          ldapsearch -H ldaps://localhost:636 -x -D "cn=Directory Manager" -b "ou=Groups,TPF-LDAPVM-LDAPSUFFIX" -W '(objectclass=groupOfUniqueNames)' | grep "dn: " | grep ",ou=Groups,"
          ```

        * Remember to replace **TPF-LDAPVM-LDAPSUFFIX** with your LDAP suffix as set above.
          * It must be prefaced by `ou=Groups,`, so it will end up looking something like this:    
            * `ou=Groups,dc=theplatformframework,dc=com`
      * This will now show the *DN* (*Distinguished Name*) for each group entry.
      * For each of these groups enter the following command:

          ```sh
          ldapdelete -H ldaps://localhost:636 -x -D "cn=Directory Manager" -W -v "DNTODELETE"
          ```

        * Where *DNTODELETE* should be replaced with the group *DN*.  
          * The group *DN* starts with the `cn=` text, **NOT** `dn: `.  
          * Example: `cn=Accounting Managers,ou=Groups,dc=theplatformframework,dc=com`
      * If the delete was successful, it will return something like *deleting entry "..."*.
      * Re-run the *ldapsearch* command above and it should not list any groups.

[Return to TOC](#toc)

