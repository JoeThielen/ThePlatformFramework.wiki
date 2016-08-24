
***
⚠ **_IMPORTANT NOTE!_ These instructions are currently in _DRAFT_ form.  These may change significantly until they are stabilized.**
***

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
| **TPF-LDAPVM-ASSECDEVICEPASS** | TPF LDAP VM LDAP Admin Server Security Device password||
| **TPF-LDAPVM-ASCSRTOKENPASS** | TPF LDAP VM LDAP Admin Server TLS/HTTPS Certificate Signing Request Token password||
| **TPF-LDAPVM-DSSECDEVICEPASS** | TPF LDAP VM LDAP Directory Server Security Device password||
| **TPF-LDAPVM-DSCSRTOKENPASS** | TPF LDAP VM LDAP Directory Server TLS/HTTPS Certificate Signing Request Token password||

<a name="tpfldap"/>
## Create LDAP VM

📌⛔⚠ **_IMPORTANT NOTE!_ This entire section (for _TPF LDAP VM_), have not yet been fully verified with Qubes**

*LDAP* can be a very strange experience for someone new and unfamiliar with it.  If you are just trying to get it installed, running, and in a usable state, these instructions can help.  However, before any sort of production use, it is advised that some studying is in order, as forethought should be used when planning for an LDAP install.  There are many settings which need to be made initially that will be much much harder (or impossible) to make if you get too far ahead!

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
      * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), write this down for the **_TPF-LDAPVM-IP_** setting value.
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
      * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), these are the values for the **_TPF-STOCKVM-ROOTPASS_** and **_TPF-STOCKVM-TPFPASS_** settings.
    * Change these passwords:
      * `passwd root`
        * ⛔⚠ **_IMPORTANT NOTE!_ DO NOT USE THE SAME PASSWORDS!  Each and every VM password should be unique.  Use established best practices here.**
        * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), write this down for the **_TPF-LDAPVM-ROOTPASS_** setting value.
      * `passwd tpf`
        * ⛔⚠ **_IMPORTANT NOTE!_ DO NOT USE THE SAME PASSWORDS!  Each and every VM password should be unique.  Use established best practices here.**
        * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), write this down for the **_TPF-LDAPVM-TPFPASS_** setting value.
  * Change the hostname
    * Run the `nmtui` command.  Choose the option to *Set system hostname*.
      * Set the hostname to *ldap.theplatformframework.com*
  * Change the IP address
    * Run the `nmtui` command again.  Choose the option to *Edit a connection*. 
      * Choose the connection *eth0* and then *Edit...*.
      * Change the IP address to the address we found above.  
        * In *IPv4 CONFIGURATION* in *Addresses*
          * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), use the value for the **_TPF-LDAPVM-IP_** setting.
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


* **_NOTE:_** Helpful information taken from: http://www.unixmen.com/install-and-configure-ldap-server-in-centos-7/


* From within the HVM, log in as the *root* user and perform the following operations.
  * Make sure the system is updated

      ```sh
      yum update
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
  * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), write this down for the **_TPF-LDAPVM-LDAPADMINPASS_** setting value.

      ```sh
      useradd ldapadmin
      passwd ldapadmin
      ```
* Install the Red Hat 389 Directory Server software and other necessary packages.

    ```sh
    yum install 389-ds-base idm-console-framework 389-adminutil 389-admin 389-admin-console 389-console 389-ds-console openldap-clients 
    ```

* Next we're going to run the LDAP configuration script.  This script asks a lot of questions.  So instead of running it manually, we're going to put the answers to all the questions in a file, then have it use that file for configuration.
  * Create a file named *ldap.inf* with the following contents:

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
      ServerIpAddress= 10.0.1.233
      ServerAdminID= admin
      ServerAdminPwd= TPF-LDAPVM-LDAPSERVERADMINPASS
      ```

    * ⚠ Some important notes here:
      * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), write the appropriate values down for the appropriate settings!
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
      * **TPF-LDAPVM-LDAPSERVERADMINPASS** is the password for the *Administration Server*.  This is a separate web app which is used for administrating the LDAP server.
  * When you are sure all the settings in your *ldap.inf* file are good, you can proceed with running the installation script...

    ```sh
    setup-ds-admin.pl --silent --file=ldap.inf
    ```

    * This should not taken long.  
    * ⛔ If any errors are displayed, they should be dealt with before continuing!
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

* Next we need to set up SSL/HTTPS encryption for the **Administration Server** web app.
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
      * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), write this down for the **_TPF-LDAPVM-CAPEMPASS_** setting value.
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
    * URL:  `http://**TPF-LDAPVM-IP:9830`
  * On the left-hand side, under the drop-down box which reads *Default View*, it should show your LDAP domain name, and then under that the LDAP servers hostname.  
  * To the left of the LDAP servers hostname is an expand icon (*a plus sign inside of a box*), click it.
  * Next it will show *Server Group* under that.  If the expand icon is not already clicked next to it, do so.
  * Click on *Administration Server*
  * Click the *Open* button to the right.
  * Click *Manage Certificates*
  * Now create a password for the *Security Device*
    * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), write this down for the **_TPF-LDAPVM-ASSECDEVICEPASS_** setting value.
  * Click the *Request* button near the bottom of the window.
  * Click the *Next* button in the bottom-right hand side of the window.
  * You are now going to fill out the options just like you did above for the Certificate Authority (CA):
    * For *Server name*, that's the host name of the LDAP server we set up previously.
      * i.e., `ldap.theplatformframework.com`
  * Click the *Next* button in the bottom-right hand side of the window.
  * For *Key and Signing Info*, click the *Next* button in the bottom-right hand side of the window.
  * On the *Token Password* screen, enter a password for this *certificate signing request (CSR)*.
    * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), write this down for the **_TPF-LDAPVM-ASCSRTOKENPASS_** setting value.
  * Click the *Save to file* button.  
    * Save it to the */root* directory and name the file with the hostname of the of the LDAP server and append *.csr* to the end of the file name.
    * i.e., `ldap.theplatformframework.com.csr`
  * Click the *Done* button.
  * Close the *389 Management Console*.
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
      openssl ca -in /etc/pki/CA/crl/ldap.theplatformframework.com.csr -out /etc/pki/CA/newcerts/ldap.theplatformframework.com.crt  -keyfile /etc/pki/CA/private/ca-cert.key -cert /etc/pki/CA/certs/ca-cert.crt
      ``

    * You will be asked for the CA pass phrase.
      * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), this is the value for the **_TPF-LDAPVM-CAPEMPASS_** setting.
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
        * URL:  `http://**TPF-LDAPVM-IP:9830`
      * On the left-hand side, under the drop-down box which reads *Default View*, it should show your LDAP domain name, and then under that the LDAP servers hostname.  
      * To the left of the LDAP servers hostname is an expand icon (*a plus sign inside of a box*), click it.
      * Next it will show *Server Group* under that.  If the expand icon is not already clicked next to it, do so.
      * Click on *Administration Server*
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
        * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), this is the value for the **_TPF-LDAPVM-ASCSRTOKENPASS_** setting.
      * Click the *Done* button.
      * Click the *Close* button.
  * The certificates should now be installed. 
  * Next we need to enable the use of encryption via our new certificate.
    * Click the *Configuration* tab near the top.
    * Click the *Encryption* tab
    * Check the checkbox for *Enable SSL for this server*
    * Check the checkbox for *Use this cipher family: RSA*
    * Click the *Save* button on the bottom-right.
    * A pop-up box should note success.
      * Click the *OK* button.
    * Close the *389 Management Console*
  * Now we need to put our *Security Device* password into a place where the LDAP Administration Server can find and use it.
  * Create a file named */etc/dirsrv/admin-serv/password.conf* and put the following contents into it.
    * Ensure to replace the value of **TPF-LDAPVM-ASSECDEVICEPASS** below.

      ```
      internal:TPF-LDAPVM-ASSECDEVICEPASS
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

* Next we need to set up SSL/HTTPS encryption for the **Directory Server**.
  * This is going to be nearly the same process as above for the *Administration Server* web app, except now it's for the *Directory Server* - the LDAP server itself.
  * The next thing we need to do is to log into the *389 Management Console*.  This is a Linux GUI application.  In order to run it we need to be running a GUI Desktop.  This does not need to be on the LDAP server itself, if we're logged in remotely via SSH and have *X forwarding* set up properly, that will work too.
  * 📌 These instructions needs to be fixed for Qubes.

    ```sh
    389-console
    ```

  * ⚠ **_IMPORTANT NOTE_**: Because we've switched the admin server to HTTPS, you must now access it via HTTPS, not HTTP.  So ensure you change the URL (noted below) if it's been auto-saved / remembered!
  * Log in using the following information:
    * Username: `admin`
    * Password as set in **TPF-LDAPVM-LDAPSERVERADMINPASS**
    * URL:  `https://**TPF-LDAPVM-IP:9830`
  * If this is the first time we're starting the *389 Management Console* after installing the SSL cert, we may get a warning about the cert being untrusted or unknown.  
    * Click the *Accept* button at the bottom.
  * On the left-hand side, under the drop-down box which reads *Default View*, it should show your LDAP domain name, and then under that the LDAP servers hostname.  
  * To the left of the LDAP servers hostname is an expand icon (*a plus sign inside of a box*), click it.
  * Next it will show *Server Group* under that.  If the expand icon is not already clicked next to it, do so.
  * Click on *Directory Server*
  * Click the *Open* button to the right.
  * Click the icon to the left of *Manage Certificates*
  * Now create a password for the *Security Device*
    * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), write this down for the **_TPF-LDAPVM-DSSECDEVICEPASS_** setting value.
  * Click the *Request* button near the bottom of the window.
  * Click the *Next* button in the bottom-right hand side of the window.
  * You are now going to fill out the options just like you did above for the Certificate Authority (CA):
    * For *Server name*, that's the host name of the LDAP server we set up previously.
      * i.e., `ldap.theplatformframework.com`
  * Click the *Next* button in the bottom-right hand side of the window.
  * For *Key and Signing Info*, click the *Next* button in the bottom-right hand side of the window.
  * On the *Token Password* screen, enter a password for this *certificate signing request (CSR)*.
    * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), write this down for the **_TPF-LDAPVM-DSCSRTOKENPASS_** setting value.
  * Click the *Save to file* button.  
    * Save it to the */root* directory and name the file with the hostname of the of the LDAP server and append *.ds.csr* to the end of the file name.  Since this file name is the same as the cert we did for the *Administration Server*, we need to differentiate it somehow, hence the *.as* part.
    * i.e., `ldap.theplatformframework.com.as.csr`
  * Click the *Done* button.
  * Close the *389 Management Console*, all windows.
* Switch back to the command-line terminal on the LDAP HVM.
* Now we need to use our *Certificate Authority (CA)* we set up earlier to sign the *Certificate Signing Request (CSR)* file which will finally generate a TLS certificate for use with HTTPS.
  * Move the *CSR* file to the */etc/pki/CA/crl* directory.

      ```sh
      mv /root/ldap.theplatformframework.com.ds.csr /etc/pki/CA/crl
      ```

  * Run the command to actually sign the request.  
    * The *.csr* file name below should match the file we just moved above.
    * The *.crt* file below in the */etc/pki/CA/newcerts/* directory should match the file name above, but instead of a *.csr* extension we want a *.crt* extension.

      ```sh
      openssl ca -in /etc/pki/CA/crl/ldap.theplatformframework.com.ds.csr -out /etc/pki/CA/newcerts/ldap.theplatformframework.com.ds.crt  -keyfile /etc/pki/CA/private/ca-cert.key -cert /etc/pki/CA/certs/ca-cert.crt
      ``

    * You will be asked for the CA pass phrase.
      * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), this is the value for the **_TPF-LDAPVM-CAPEMPASS_** setting.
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
        * URL:  `http://**TPF-LDAPVM-IP:9830`
      * On the left-hand side, under the drop-down box which reads *Default View*, it should show your LDAP domain name, and then under that the LDAP servers hostname.  
      * To the left of the LDAP servers hostname is an expand icon (*a plus sign inside of a box*), click it.
      * Next it will show *Server Group* under that.  If the expand icon is not already clicked next to it, do so.
      * Click on *Administration Server*
      * Click the *Open* button to the right.
      * Click the icon to the left of *Manage Certificates*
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
        * 📝 If you're using the [track1 settings cheat sheet](track1-settings_cheat_sheet), this is the value for the **_TPF-LDAPVM-ASCSRTOKENPASS_** setting.
      * Click the *Done* button.
      * Click the *Close* button.
  * The certificates should now be installed. 

  * Next we need to enable the use of encryption via our new certificate.
    * Click the *Configuration* tab near the top.
    * Click the *Encryption* tab
    * Check the checkbox for *Enable SSL for this server*
    * Check the checkbox for *Use this cipher family: RSA*
    * Click the *Save* button on the bottom-right.
    * A pop-up box should note success.
      * Click the *OK* button.
    * Close the *Administration Server* window.





