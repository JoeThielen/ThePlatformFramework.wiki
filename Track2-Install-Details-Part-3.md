These are part **3** of **3** of the detailed steps required to set up a track2 install.


***
⚠ **_IMPORTANT NOTE!_ These instructions are currently in _DRAFT_ form.  These may change significantly until they are stabilized.**
***

**Legend:**d
* The ⛔ symbol indicates a very important warning, something you must not ignore.
* The ⚠ symbol indicates an important note or warning, something you should pay attention to. 
* The 📝 symbol indicates a reference to a setting in the [Track2-Settings Cheat Sheet](track2-settings_cheat_sheet).
* The ⟳ symbol indicates a full Qubes machine reboot is required. 
* The 📌 symbol indicates information in this page which will likely be updated in the future.
* The ✹ symbol indicates a *personal preference*, information which may be safely ignored.


<a name="toc"/></a>
## Table of Contents (TOC)
* [Create TPF eSign VM](#tpfesign)
  * [Clone stock CentOS HVM to new eSign VM](#tpfesign_clone)
  * [Configure networking / hostname / hosts](#tpfesign_net)
  * [Enable networking between *tpf-esign*, *tpf-admin*, *tpf-primary*, and *tpf-work*](#tpfesign_worknet)
  * [Enable VM autostart on boot and crash](#tpfesign_autostart)
  * [Set up *TPF* Digital Signature CA](#tpfesign_ca)
  * [Create SSL/TLS certificate for this server](#tpfesign_ssl)
  * [Set up SignServer](#tpfesign_signserver)
* [Create TPF File Storage VM](#tpffiles)
  * [Clone stock CentOS HVM to new file storage VM](#tpffiles_clone)
  * [Configure networking / hostname / hosts](#tpffiles_net)
  * [Enable networking between *tpf-files*, *tpf-admin*, *tpf-primary*, and *tpf-work*](#tpffiles_worknet)
  * [Enable VM autostart on boot and crash](#tpffiles_autostart)
  * [Set up File Storage Service](#tpffiles_service)
* [Create automated backups from VMs to *tpf-admin*](#tpfbackups)
  * [Backup *tpf-keycloak*](#tpfbackups_kc)
    * [*tpf-keycloak* prerequisite work](#tpfbackups_kc_prereq)
    * [Keycloak backup](#tpfbackups_kc_backup)
  * [Backup *tpf-primary*](#tpfbackups_primary)
    * [*tpf-primary* prerequisite work](#tpfbackups_primary_prereq)
    * [Primary backup](#tpfbackups_primary_backup)
  * [Backup *tpf-cidme*](#tpfbackups_cidme)
    * [*tpf-cidme* prerequisite work](#tpfbackups_cidme_prereq)
    * [CIDME backup](#tpfbackups_cidme_backup)
  * [Backup *tpf-db*](#tpfbackups_db)
    * [*tpf-db* prerequisite work](#tpfbackups_db_prereq)
    * [DB backup](#tpfbackups_db_backup)
  * [Backup *tpf-esign*](#tpfbackups_esign)
    * [*tpf-esign* prerequisite work](#tpfbackups_esign_prereq)
    * [eSign backup](#tpfbackups_esign_backup)
* [APPENDIX](#appendix)
  * [Importing SSL/TLS certificates](#certimport)
  * [Create a client certificate](#createclientcert)
  * [Add a PDF signer to SignServer](#addpdfsigner)


<a name="tpfesign"/></a>
## Create TPF eSign VM

⚠ **_IMPORTANT NOTE!_**  If you do not need an e-signature VM, then all steps related to *tpf-esign* are **optional**!!  

⚠ **_IMPORTANT NOTE!_**  If you do need an e-signature VM, and **you are not an _expert_ in regards to certificate authorities**, then ensure that you've followed the previous TPF Certificate Authority section!

The TPF eSign VM provides database services to *tpf-primary*.  For TPF, we're going to set up the [*SignServer*](https://www.signserver.org) package.

[Return to TOC](#toc)


<a name="tpfesign_clone"/></a>
### Clone stock CentOS HVM to new TPF eSign VM

* From a terminal in *Dom0*:
  * Clone the new HVM named *tpf-esign* from *tpf-stock_centos_7*

      ```sh
      qvm-clone tpf-stock_centos_7 tpf-esign
      ```

  * Set the HVM's firewall to *tpf-firewall* and set the HVM label.

      ```sh
      qvm-prefs -s tpf-esign netvm tpf-firewall
      qvm-prefs -s tpf-esign label gray
      ```

  * Get the IP address for the new VM:

      ```sh
      qvm-ls -n tpf-esign
      ```

    * The IP address is in the *ip* column
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-ESIGNVM-IP_** setting value.
  * Start the HVM manually (unless you are going to reboot)

      ```sh
      qvm-start tpf-esign
      ```

[Return to TOC](#toc)


<a name="tpfesign_net"/></a>
### Configure networking / hostname / hosts

* From within the HVM, log in as the *root* user and perform the following operations.
  * Change the user passwords
    * Because we just cloned the *stock CentOS 7 HVM*, The *root* and *tpf* user passwords are the same as those used in that HVM (*stock CentOS 7 HVM*).
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), these are the values for the **_TPF-STOCKVM-ROOTPASS_** and **_TPF-STOCKVM-TPFPASS_** settings.
    * Change these passwords:
      * `passwd root`
        * ⛔⚠ **_IMPORTANT NOTE!_ DO NOT USE THE SAME PASSWORDS!  Each and every VM password should be unique.  Use established best practices here.**
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-ESIGNVM-ROOTPASS_** setting value.
      * `passwd tpf`
        * ⛔⚠ **_IMPORTANT NOTE!_ DO NOT USE THE SAME PASSWORDS!  Each and every VM password should be unique.  Use established best practices here.**
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-ESIGNVM-TPFPASS_** setting value.
  * Change the hostname
    * Run the `nmtui` command.  Choose the option to *Set system hostname*.
      * Set the hostname to *esign.tpf.local*
  * Change the IP address
    * Run the `nmtui` command again.  Choose the option to *Edit a connection*. 
      * Choose the connection *eth0* and then *Edit...*.
      * Change the IP address to the address we found above.  
        * In *IPv4 CONFIGURATION* in *Addresses*
          * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), use the value for the **_TPF-ESIGNVM-IP_** setting.
          * ⚠ *Ensure to append `/32` to the end of the IP Address!*
            * ⛔ NOT `/24`, otherwise Qubes networking will have issues!
        * The other information should remain the same.
  * Update the */etc/hosts* file
    * Edit the */etc/hosts* file
      * Change the line for *stock.tpf.local*
        * Change the hostname from *stock* to *esign* (should be done twice on that line, for each instance of the hostname *stock*).
        * Change the IP address to what we just set up.
      * Also add a new line for the following HVMs:
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), use the referenced values.

          ```
          TPF-PRIMARYVM-IP  primary.tpf.local primary
          TPF-ADMINVM-IP  admin.tpf.local primary
          ```

* Now reboot the eSign HVM.  
  * ⚠ Qubes doesn't actually allow VMs to be automatically rebooted, so just shut it down, then you'll have to start it again manually.

[Return to TOC](#toc)


<a name="tpfesign_worknet"/></a>
### Enable networking between *tpf-esign*, *tpf-admin*, *tpf-primary*, and *tpf-work*.

Just like we did previously with *tpf-stock_centos_7* we're going to enable *tpf-admin*, *tpf-work*, and *tpf-primary* to talk to *tpf-esign*.

* Start a new terminal in *tpf-firewall*.
* Edit the file */rw/config/qubes-firewall-user-script*
  * Add the following rules:
    * Don't forget to replace the values for **TPF-WORKVM-IP**, **TPF-PRIMARYVM-IP**, **TPF-ADMINVM-IP**, and **TPF-ESIGNVM-IP** below!
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), use the referenced values.

        ```sh
        # Allow tpf-work and tpf-esign to talk to each other.
        iptables -I FORWARD 2 -s TPF-WORKVM-IP -d TPF-ESIGNVM-IP -j ACCEPT
        iptables -I FORWARD 2 -s TPF-ESIGNVM-IP -d TPF-WORKVM-IP -j ACCEPT
        # Allow tpf-primary and tpf-esign to talk to each other.
        iptables -I FORWARD 2 -s TPF-PRIMARYVM-IP -d TPF-ESIGNVM-IP -j ACCEPT
        iptables -I FORWARD 2 -s TPF-ESIGNVM-IP -d TPF-PRIMARYVM-IP -j ACCEPT
        # Allow tpf-admin and tpf-esign to talk to each other.
        iptables -I FORWARD 2 -s TPF-ADMINVM-IP -d TPF-ESIGNVM-IP -j ACCEPT
        iptables -I FORWARD 2 -s TPF-ESIGNVM-IP -d TPF-ADMINVM-IP -j ACCEPT
        ```

* Now run the */rw/config/qubes-firewall-user-script* script to enable the rules right now for the current session, as this file only runs on bootup.

    ```sh
    sudo /rw/config/qubes-firewall-user-script
    ```

* The *tpf-esign* VM and *tpf-primary*, *tpf-work* and *tpf-admin* HVMs should now to be able to talk to each other.
* Next we want to add a hostname entry in */etc/hosts* on *tpf-work*, *tpf-admin*, and *tpf-primary* for *tpf-esign*.
  * Repeat the following directions on each of the above mentioned HVMs (except *tpf-esign* itself):
  * From a terminal in the appropriate HVM edit the */etc/hosts* file.
    * Add a line like the following:
      * Don't forget to replace the value for **TPF-ESIGNVM-IP** below!
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is the **_TPF-ESIGNVM-IP_** setting value.

        ```
        TPF-ESIGNVM-IP  esign.tpf.local db
        ```
[Return to TOC](#toc)


<a name="tpfesign_autostart"/></a>
### Enable VM autostart on boot and crash

Because this VM is custom we need a custom way to have it automatically start on boot, restart automatically on failure/crash, and shutdown properly.  We can achieve this via *systemd*.  

Unfortunately, for several reasons related to how services/sessions in Qubes work, we need to create separate systemd service files for startup and shutdown in order to ensure reliable operation.  In particular we need to create a systemd timer to ensure the HVM does not start until the GUI is fully up and running.

* In a terminal in *dom0*:
  * Create a file named `/usr/lib/systemd/system/tpf-esign-hvm-startup.service` with the following contents:

      ```
      [Unit]
      Description=Start the tpf-esign HVM, restart on HVM crash/shutdown.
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
      ExecStart=/bin/qvm-start tpf-esign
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
      PIDFile=/var/run/qubes/qubesdb.tpf-esign.pid
      
      [Install]
      WantedBy=graphical.target
      ```

  * Create a file named `/usr/lib/systemd/system/tpf-esign-hvm-startup.timer` with the following contents:

      ```
      [Unit]
      Description=Start the tpf-esign HVM with a timer, ensuring it starts when the GUI has been fully loaded.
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
      Unit=tpf-esign-hvm-startup.service
      
      [Install]
      WantedBy=graphical.target
      ```

  * Create a file named `/usr/lib/systemd/user/tpf-esign-hvm-shutdown.service` with the following contents:

      ```
      [Unit]
      # This script ensures that the HVM will be stopped at user logout/shutdown, 
      # otherwise the system will hang on shutdown/reboot.
      Description=Stop the tpf-esign VM on user logout/system shutdown.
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
      ExecStop=/bin/sudo /bin/qvm-shutdown tpf-esign --force --wait

      [Install]
      WantedBy=default.target
      ```

  * Then enable these service using this command:
    * ⛔⚠ **_IMPORTANT NOTE!_**  These commands should be executed in the *dom0* terminal when **NOT** in **sudo** nor **su** mode (*i.e., not as root or a user with elevated privileges*)!  This is because the second command needs to run as the *tpfadmin* user itself.

      ```sh
      systemctl enable tpf-esign-hvm-startup.timer
      systemctl --user enable tpf-esign-hvm-shutdown
      systemctl --user start tpf-esign-hvm-shutdown
      ```

[Return to TOC](#toc)


<a name="tpfesign_ca"/></a>
### Set up *TPF* Digital Signature CA

⛔⚠ **_IMPORTANT NOTE!_**  This section is NOT complete!!!

At the heart of our electronic/digital signature system lie our *certificate authority* (*CA*).  Recall that previously we set up three CAs already.  The last one was for signing certificates related to *TPF* VM HTTPS communications.  This new one will be for generating *and* signing certificates used by individual people, i.e., the users of your application(s).  

* Start a terminal session in *tpf-esign* and become the *root* user.
* The first thing we want to do is create a new user.  The CA will be created and maintained by this user.  
  * This user will be named *caadmin*.

    ```sh
    adduser caadmin
    ```

* Now become the new user.

    ```sh
    su caadmin
    ```

* Go to the *caadmin* users home directory and create a new sub directory for the CA.

    ```sh
    cd
    mkdir ca-tpf-esign
    chmod 700 ca-tpf-esign
    cd ca-tpf-esign
    ```

* Setup the directory structure and initialize some files.

  ```sh
  mkdir certs crl csr newcerts private
  chmod 700 private
  touch index.txt
  echo 1000 > serial
  echo 1000 > crlnumber
  ```

* Next create a file named `/home/caadmin/ca-tpf-esign/ca-tpf-esign.conf` and add the following contents:

  ```
  # OpenSSL intermediate CA configuration file.
  # Pieces of this were taken from the following links:
  # http://pki-tutorial.readthedocs.io/en/latest/expert/network-ca.conf.html
  # http://pki-tutorial.readthedocs.io/en/latest/expert/component-ca.conf.html
  # https://jamielinux.com/docs/openssl-certificate-authority/_downloads/root-config.txt

  [ ca ]
  # `man ca`
  default_ca = CA_default

  [ CA_default ]
  ca                = ca-tpf-esign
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
  x509_extensions   = usr_cert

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
  organizationalUnitName_default  = (Project Short/Abbr Name Here) eSign Certificate Authority
  commonName_default              = (Short/Abbr Organization Name Here) (Project Short/Abbr Name Here) eSign CA
  emailAddress_default            = 

  [ usr_cert ]
  # Extensions for client certificates (`man x509v3_config`).
  basicConstraints = CA:FALSE
  nsCertType = client, email
  nsComment = "OpenSSL Generated Client Certificate"
  subjectKeyIdentifier = hash
  authorityKeyIdentifier = keyid,issuer
  keyUsage = critical, nonRepudiation, digitalSignature, keyEncipherment
  extendedKeyUsage = clientAuth, emailProtection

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

* Create *private* *TPF* esign CA key
  * This will ask for a new password.  This password is also extremely important, as it's the password to your *TPF* esign CA, which will be used to sign certificates for nearly all *TPF* users.   Always keep all CA passwords somewhere safe!
    * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-ESIGNVM-TPFESIGNCAKEYPASS_** setting value.

  ```sh
  openssl genrsa -aes256 -out private/ca-tpf-esign.key.pem 4096
  ```

* After key creation we're fixing the file permissions.

  ```sh
  chmod 400 private/ca-tpf-esign.key.pem
  ```

* Next we will create the *certificate signing request* (*CSR*).
  * It will ask for the password we just created.
  * This CA *TPF*-specific.  This CA will reference the *TPF* name.  Therefore, if you are using *TPF* to build a branded system/product and you want to hide *TPF* related names, then, only when specifically instructed below, you may replace *TPF* with your project name, so your project and/or product name is displayed instead of *TPF*.
    * **_THIS IS IMPORTANT!_**  Unlike the other CAs we've created so far, none of them will be seen much by the outside world.  The certificates generated/signed by the esign CA *will* be seen by other people, especially when digital signatures are reviewed and/or checked!  Therefore it is important they represent your organization and/or product!
  * The country and organization name MUST match what was entered above for both the root and *TPF* intermediate CAs.  However the state and locality do not need to match.
  * For *Organizational Unit Name* you should enter a short and/or abbreviated version of your project/brand name, followed by the text *eSign Certificate Authority*.  This identifies that the certificates signed and/or generated by this CA are not associated with the Root CA (but are subordinate to it) and are directly associated with one aspect of the specific project.
  * For *Common Name* you should use the following three things, one after another (separated by a space):
    * A short and/or abbreviated version of your organization name (does NOT need to match the full one we just typed in).
    * A short and/or abbreviated version of your project/brand name.
    * The text "eSign CA"
    * For example:
      * Short organization name: **NASA** (as opposed to what the acronym *NASA** stands for)
      * Short project/brand name: **ISS** (as opposed to what the acronym **ISS** stands for)
      * This would result in a *Common Name* of: *NASA ISS eSign CA*.
  * Then enter the e-mail address of someone who would have knowledge of these CAs.  For an organization with more than one IT staff it would make sense to use a generic alias and not a persons direct e-mail, due to staff turnover.  This e-mail address may be more specific to the *TPF*-related project, if that is applicable.  This e-mail address may receive inquiries about digital signatures, as it will be listed in the cert itself.

  ```sh
  openssl req -config ca-tpf-esign.conf -new -sha256 -key private/ca-tpf-esign.key.pem -out csr/ca-tpf-esign.csr.pem
  ```

* Now we need to have our *TPF*-specific intermediate CA sign the *CSR* we just created.  This means we will need to copy our CSR to *tpf-ca*, which will require going to/from *tpf-work*. Recall that *tpf-ca* has no networking of it's own, so we must make use of Qubes functionality to copy files.  However, Qubes can not directly talk to the *tpf-esign* VM, therefore we must use *tpf-work* to first grab the file, then use *dom0* to get the file transferred to *tpf-ca*.  Then we need to make the reverse trip to get the signed CA cert back to *tpf-esign*!

  * **_TODO_** Instructions fo copying CSR file to *tpf-ca*!

  * On *tpf-ca* as the root user...
  * Go to the `/root/ca-tpf-intermediate` directory.

    ```sh
    cd /root/ca-tpf-intermediate
    ```

  * Have the intermediate CA sign the new eSign CA CSR.
    * Here you will use the password for the *intermediateCA*, **NOT** the *eSign CA*!!!
    * `openssl ca -config ca-tpf-intermediate.conf -extensions v3_ca -notext -in csr/ca-tpf-esign.csr.pem -out newcerts/ca-tpf-esign.cert.pem`

  * Create what is called a *PEM bundle* or *CA chain*.  This is a file which contains the public *esign* CA certificate, the public *Intermediate* CA certificate, as well as the public *Root* CA certificate.  This is useful in situations where you just want to distribute one file as opposed to two or more.  
    * Then fix the permission on the file.

    ```sh
    cat newcerts/ca-tpf-esign.cert.pem ../ca-tpf-intermediate/certs/ca-tpf-intermediate.cert.pem ../ca-org-root/certs/ca-org-root.cert.pem > certs/ca-tpf-esign-chain.cert.pem
    chmod 444 certs/ca-tpf-esign-chain.cert.pem
    ```

  * **_TODO_** Instructions fo copying signed cert and CA chain files back to *tpf-esign*!

  * Now move new signed public cert to the eSign CA dir, go there, then fix the file permissions on the new certificate.

    ```sh
    mv /tmp/ca-tpf-esign.cert.pem /tmp/ca-tpf-esign-chain.cert.pem /home/caadmin/ca-tpf-esign/certs
    cd /home/caadmin/ca-tpf-esign
    chmod 444 certs/ca-tpf-esign.cert.pem certs/ca-tpf-esign-chain.cert.pem
    ```

* Finally, we can edit the `/home/caadmin/ca-tpf-esign.conf` file to add some defaults for use when generating new certificates.
  * Edit the file `/home/caadmin/ca-tpf-esign.conf`.
  * Find the line which begins `countryName_default`.
    * Change this to match your country.
  * For `stateOrProvinceName_default` and `localityName_default` put in the most common settings.  If you will be generating certificates for people in different cities/states, just choose the one city/state which be used the most.
    * These are not *hard-coded* settings, they're just default items which come up when generating the new certificates, and these settings can be overridden.
  * For `organizationName_default` and `organizationalUnitName_default` put in the same settings that you used when creating the eSign CA itself.
  * For `commonName_default` put in `Full name of client/person` (do *not* replace it with an actual name here).
  * For `emailAddress_default` put in `The e-mail address of this client/person` (do *not* replace it with an actual e-mail address here).
* Now, when certificates are generated using this config file, most of the prompts will be defaulted, and for the ones which require manual entry there are helpful prompts.


We now have a functional *TPF*-specific CA for specific use with creating user certs.  Those certs can then be used to sign and/or encrypt files.

The first certificate you should create should be a default one for the *TPF* system.  Create this certificate now:
* Reference the [Create a client certificate](Track2-Install-Details-Part-3#createclientcert) section in the appendix of this document.
* For every instance of *CLIENT.FULL.NAME* substitute `TPF` **OR** the name of your project/brand.  If your application will be signing documents using the default system certificate, enter the name as you would want it to be shown.  Replace spaces with periods where appropriate!

**_IMPORTANT NOTE_** Now would be a good time to copy *ca-tpf-esign-chain.cert.pem* to *tpf-work* and likely *tpf-admin* too for easy access.  This file is meant for distribution outside of IMSFAY.  i.e., this is what should be imported into web browsers and other things like Acrobat PDF reader, as it's involved in verifying digital signatures.    For further information regarding importing these certificates see the [Importing SSL/TLS certificates](Track2-Install-Details-Part-3#certimport) section in the appendix to this document.

This file can and likely should be renamed for distribution, something like *TPF_digital_signature_verification_cert.pem*.    Replace *TPF* with a short and/or abbreviated version of your project.  You may also put your organization name in there to add further significance.

[Return to TOC](#toc)


<a name="tpfesign_ssl"/></a>
### Create SSL/TLS certificate for this server

**_IMPORTANT NOTE!_** This is different than the *TPF* eSign CA we just created.  This section will make use of the *TPF* Server CA instead.

The SignServer server, just like the Keycloak server, does not run traditional *Apache* web server, instead it uses the *Wildfly* platform.   Regardless, it can make use of an SSL/TLS certificate.  We've already set up our own CA for generating SSL/TLS certificates for our servers, so we can go ahead and generate the certificate to be used.

**_IMPORTANT NOTES:_** For the rest of this section, *target server* refers to the *eSign* VM.

* On *tpf-esign* as the *root* user...
  * Move to the */etc/pki/tls/* directory, where *SSL/TLS* certs are made/stored.

    ```sh
    cd /etc/pki/tls/
    ```

  * Generate private key and fix the file permission
    * This will not ask for a password.  Certs used for servers should not require a password, otherwise the server will fail to automatically start on reboot without assistance.

    ```sh
    openssl genrsa -out private/esign.tpf.local.key.pem 2048
    chmod 400 private/esign.tpf.local.key.pem
    ```

  * Generate *Certificate Signing Request* (*CSR*)
    * The country, state, locality, and organization name MUST match what was entered above for the *top-level* organization Root CA.
    * For *Organizational Unit Name* use `TPF` - This is for intra-*TPF* use only and will not be viewed by any end-users.
    * For *Common Name* use `esign.tpf.local`
    * Then enter the e-mail address of someone who would have knowledge of these CAs.  For an organization with more than one IT staff it would make sense to use a generic alias and not a persons direct e-mail, due to staff turnover.  This e-mail address may be more specific to the *TPF*-related project, if that is applicable.

    ```sh
    openssl req -config openssl.cnf -key private/esign.tpf.local.key.pem -new -sha256 -out certs/esign.tpf.local.csr.pem
    ```

  * Fix the file permission of the CSR

    ```sh
    chmod 444 certs/esign.tpf.local.csr.pem
    ```

* Now we must copy the *esign.tpf.local.csr.pem* file to the *tpf-ca* VM.  This has been covered in previous sections (see [the Keycloak SSL/TLS cert section](#tpfkc_ssl) for reference!).

* Next open a terminal on *tpf-ca* and become the *root* user...
  * First move the CSR to the *TPF* server CA CSR directory, then go there...

    ```sh
    mv /home/user/QubesIncoming/dom0/esign.tpf.local.csr.pem ~/ca-tpf-server/csr
    cd ~/ca-tpf-server
    ```

  * Have the *TPF* server CA sign the CSR
    * You will be asked for the *TPF* server CA password.
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is the value for the  for the **_TPF-CAVM-TPFSERVERCAKEYPASS_** setting.

    ```sh
    openssl ca -config ca-tpf-server.conf -extensions server_cert -notext -in csr/esign.tpf.local.csr.pem -out newcerts/esign.tpf.local.cert.pem
    ```

  * Fix the permission of the new public certificate and verify it has a valid chain of trust by comparing it with the *TPF* server CA chain.
    * It should say *OK* when finished!

    ```sh
    chmod 444 newcerts/esign.tpf.local.cert.pem
    openssl verify -CAfile certs/ca-tpf-server-chain.cert.pem newcerts/esign.tpf.local.cert.pem
    ```

* Now we must copy the *esign.tpf.local.csr.pem* file from *tpf-ca* back to the *tpf-esign* VM.  This has been covered in previous sections (see [the Keycloak SSL/TLS cert section](#tpfkc_ssl) for reference!).
  * **_IMPORTANT NOTE!_** Place the file in the */tmp* directory!

* Finally we need to switch back to *tpf-esign* and put the files where they belong.
  * Switch back to *tpf-esign* as the root user...
  * Move the signed public certificate to `/etc/pki/tls/certs` and fix it's file permission.

    ```sh
    cd /etc/pki/tls
    mv /tmp/esign.tpf.local.cert.pem certs
    chmod 444 certs/esign.tpf.local.cert.pem
    ```
  
  * Go to the `/etc/pki/tls/private` directory then make a backup of the current private key

    ```sh
    cd /etc/pki/tls/private
    \mv -f localhost.key localhost.key.old01
    chmod 400 localhost.key.old01
    ```

  * Link the new private key localhost.key, and fix permissions

    ```sh
    ln -s esign.tpf.local.key.pem localhost.key
    chmod 400 localhost.key esign.tpf.local.key.pem
    ```

  * Go to the `/etc/pki/tls/certs` directory then make a backup of the current public cert

    ```sh
    cd /etc/pki/tls/certs
    \mv -f localhost.crt localhost.crt.old01
    chmod 400 localhost.crt.old01
    ```

  * Link the new public cert to localhost.crt, and fix permissions

    ```sh
    ln -s esign.tpf.local.cert.pem localhost.crt
    chmod 400 localhost.crt esign.tpf.local.cert.pem
    chown root:root localhost.crt esign.tpf.local.cert.pem
    ```

The new private key and public certificates are now installed and available for use.

[Return to TOC](#toc)


<a name="tpfesign_signserver"/></a>
### Set up SignServer

⛔⚠ **_IMPORTANT NOTE!_**  This section is NOT complete!!!

*SignServer* is a software package which is built on top of the [*Wildfly 9*](http://www.wildfly.org) package.  Before we can install and configure SignServer, we must get that other software installed and configured first.

* On the *tpf-esign* VM, as the root user:
  * Install & configure mariadb (mysql) and the JDBC driver

      ```sh
      yum install -y mariadb mariadb-server mysql-connector-java
      systemctl start mariadb
      systemctl enable mariadb
      ```

  * Remove extra *MySQL* root users, change root user password, change root username to *tpfadmin*, and add a user named *tpfbackup* for backups (read-only):
    * Replace *TPF-ESIGNVM-MYSQLPASS* and *TPF-ESIGN-BKUPMYSQLPASS' below with the new passwords you want.
      * ⛔⚠ **_DO NOT USE THE SAME PASSWORDS!!!_**
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write these down for the **_TPF-ESIGNVM-MYSQLPASS_** and **_TPF-ESIGNVM-BKUPMYSQLPASS_** setting values.

        ```sh
        mysql mysql
        DELETE FROM user WHERE user='root' AND host!='localhost';
        SET PASSWORD FOR 'root'@'localhost' = PASSWORD('TPF-ESIGNVM-MYSQLPASS');
        UPDATE user SET user='tpfadmin' WHERE user='root' AND host='localhost';
        CREATE USER 'tpfbackup'@'localhost' IDENTIFIED BY 'TPF-ESIGNVM-BKUPMYSQLPASS';
        GRANT SELECT,LOCK TABLES ON signserver.* TO 'tpfbackup'@'localhost';
        FLUSH PRIVILEGES;
        CREATE DATABASE signserver;
        quit
        ```

  * Add SignServer required setting for MySQL:
    * Edit */etc/my.cnf*
      * In the *[mysqld]* section. add this:
        ```binlog_format=row```
    * Restart MySQL:
      * ```systemctl restart mariadb```

  * Install other prerequisites:
    * Java JDK - OpenJDK 8 (1.8.0) / Apache Ant

      ```sh
      yum install -y java-1.8.0-openjdk ant
      ```

    * Create a base directory for SignServer.  Note that SignServer and Wildfly 9 exist in separate directories.  Therefore, we're going to place them in their own base directory for cleanliness.
      * `mkdir /opt/signserver`

    * SignServer requires some environmental variables.  We're going to place these into an executable file in /opt/signserver for easy reference.
      * NOTE!  When dealing with scripts which attempt to create environmental variables, you can't just run them as-is, as they won't actually create these variables in the environment.  Even if you `export` them.  You must `source` the script instead of running it, like this: `source /opt/signserver/setenvvars.sh`
      * Create a file named `/opt/signserver/setenvvars.sh` and add the following contents:

        ```sh
        #!/bin/bash

        export APPSRV_HOME=/opt/signserver/wildfly
        export SIGNSERVER_NODEID=node1
        export SIGNSERVER_HOME=/opt/signserver/signserver
        ```

      * Set the script to be executable, then go ahead and run it (via `source`) as explained above.

        ```sh
        chmod 770 /opt/signserver/setenvvars.sh
        source /opt/signserver/setenvvars.sh
        ```

    * Wildfly 9 - The *SignServer* install instructions state to use *Wildfly 9* specifically, even though Wildfly 10 and even Wildfly 11 are available.

      ```sh
      cd /opt/signserver
      wget http://download.jboss.org/wildfly/9.0.2.Final/wildfly-9.0.2.Final.tar.gz
      tar -xzvf wildfly-9.0.2.Final.tar.gz
      ln -s /opt/signserver/wildfly-9.0.2.Final /opt/signserver/wildfly
      ```

  * Configure Wildfly 9 to use MySQL
    * First create the appropriate directory for the MySQL config file and copy the MySQL Java connector file to it:

      ```sh
      mkdir -p /opt/signserver/wildfly/modules/system/layers/base/org/mysql/main
      cp /usr/share/java/mysql-connector-java.jar /opt/signserver/wildfly/modules/system/layers/base/org/mysql/main
      ```

    * Now create a file named `/opt/signserver/wildfly/modules/system/layers/base/org/mysql/main/module.xml` and add the following contents:

      ```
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

  * Create the Wildfly keystore and truststore files.
    * First create the directory where these two files will go:
      * ```mkdir /opt/signserver/wildfly/standalone/configuration/keystore```
    * For the keystore:
      * The first key created will be used for the Wildfly SSL cert.
    * Here we're going to import the SSL/TLS certificate we created in a previous section for esign.tpf.local.
    * Before we can import the certificates, we must put them in a format that Wildfly is capable of importing.
      * For the export password, create a password. Then enter it again.  This password will be used here as well as for the keystore we're going to create shortly.
        * 📝 If you're using the track2 settings cheat sheet, write this down for the **_TPF-ESIGNVM-KEYSTOREPASS_** setting value.

      ```sh
      cd /etc/pki/tls
      openssl pkcs12 -export -name localhost -in certs/esign.tpf.local.cert.pem -inkey private/esign.tpf.local.key.pem > private/esign.tpf.local.p12
      ```

    * Fix the file permissions on this file.

      ```sh
      chmod 400 private/esign.tpf.local.p12
      ```

    * Now move to the Wildfly configuration directory `/opt/signserver/wildfly/standalone/configuration/keystore` and create a new keystore by importing the SSL/TLS certs we just exported.
      * This will ask you for a new password for the keystore, then it will ask for the password of the file we just created.  Use the same password for all, as this is all for the same purpose.

      ```sh
      cd /opt/signserver/wildfly/standalone/configuration/keystore
      keytool -importkeystore -srckeystore /etc/pki/tls/private/esign.tpf.local.p12 -destkeystore keystore.jks
      ```

    * For the truststore:

      ```sh
      keytool -genkey -alias localhost -keyalg RSA -keystore /opt/signserver/wildfly/standalone/configuration/keystore/truststore.jks -storetype PKCS12
      ```

       * Answer the questions with the following data:
        * For the truststore password, create a password.  Then enter it again.
          * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-ESIGNVM-TRUSTSTOREPASS_** setting value.
        * For the next *6* questions just press `ENTER`.
          * The questions all begin with the phrase *What is your ...*.
          * This key will be removed, so it's of no consequence.
        * For the final question, *Is CN=Unknown...correct?* type `yes` and press `ENTER`.
        * Remove the initial key created in the truststore file we just created so it's truly blank.
          * This will ask for the truststore password you just created above.

            ```sh
            keytool -delete -alias localhost -keystore /opt/signserver/wildfly/standalone/configuration/keystore/truststore.jks -storetype PKCS12
            ```

  * Start Wildfly server
        
    ```sh
    /opt/signserver/wildfly/bin/standalone.sh
    ```

  * Open another terminal (in *tpf-work* VM), then SSH into *tpf-esign*, become root, then do the following:
    * Issue the following commands to configure Wildfly 9:
      * Be sure to replace the values for **_TPF-ESIGNVM-MYSQLPASS_**, **_TPF-ESIGNVM-KEYSTOREPASS_**, and **_TPF-ESIGNVM-TRUSTSTOREPASS_**.
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), these are the values for the **_TPF-ESIGNVM-MYSQLPASS_**, **_TPF-ESIGNVM-KEYSTOREPASS_**, and **_TPF-ESIGNVM-TRUSTSTOREPASS_** settings.


    ```sh
    /opt/signserver/wildfly/bin/jboss-cli.sh --connect "/subsystem=datasources/jdbc-driver=org.mysql:add(driver-name=org.mysql,driver-module-name=org.mysql,driver-xa-datasource-class-name=org.mysql)","data-source add --name=signserverds --driver-name=\"org.mysql\" --connection-url=\"jdbc:mysql://localhost/signserver\" --jndi-name=\"java:/SignServerDS\" --use-ccm=true --user-name=\"tpfadmin\" --password=\"TPF-ESIGNVM-MYSQLPASS\" --validate-on-match=true --background-validation=false --prepared-statements-cache-size=50 --share-prepared-statements=true --min-pool-size=5 --max-pool-size=150 --pool-prefill=true --transaction-isolation=TRANSACTION_READ_COMMITTED --check-valid-connection-sql=\"select 1;\" --enabled=true";

    /opt/signserver/wildfly/bin/jboss-cli.sh --connect "/interface=http:add(inet-address=\"0.0.0.0\")","/interface=httpspub:add(inet-address=\"0.0.0.0\")","/interface=httpspriv:add(inet-address=\"0.0.0.0\")","/subsystem=remoting/http-connector=http-remoting-connector:remove","/subsystem=remoting/http-connector=http-remoting-connector:add(connector-ref=\"remoting\",security-realm=\"ApplicationRealm\")","/socket-binding-group=standard-sockets/socket-binding=remoting:add(port=\"4447\")","/subsystem=undertow/server=default-server/http-listener=remoting:add(socket-binding=remoting)";

    /opt/signserver/wildfly/bin/jboss-cli.sh --connect "/socket-binding-group=standard-sockets/socket-binding=httpspriv:add(port=\"8443\",interface=\"httpspriv\")","/core-service=management/security-realm=SSLRealm:add()","/core-service=management/security-realm=SSLRealm/server-identity=ssl:add(keystore-path=\"keystore/keystore.jks\", keystore-relative-to=\"jboss.server.config.dir\", keystore-password=\"TPF-ESIGNVM-KEYSTOREPASS\", alias=\"localhost\")","/core-service=management/security-realm=SSLRealm/authentication=truststore:add(keystore-path=\"keystore/truststore.jks\", keystore-relative-to=\"jboss.server.config.dir\", keystore-password=\"TPF-ESIGNVM-TRUSTSTOREPASS\")","/subsystem=undertow/server=default-server/https-listener=httpspriv:add(socket-binding=\"httpspriv\", security-realm=\"SSLRealm\", verify-client=REQUIRED)","/socket-binding-group=standard-sockets/socket-binding=httpspub:add(port=\"8442\",interface=\"httpspub\")","/subsystem=undertow/server=default-server/https-listener=httpspub:add(socket-binding=\"httpspub\", security-realm=\"SSLRealm\")";

    /opt/signserver/wildfly/bin/jboss-cli.sh --connect "/subsystem=webservices:write-attribute(name=wsdl-host, value=jbossws.undefined.host)","/subsystem=webservices:write-attribute(name=modify-wsdl-address, value=true)";

    /opt/signserver/wildfly/bin/jboss-cli.sh --connect ":reload";
    ```

  * Download & setup SignServer

    ```sh
    cd /opt/signserver
    wget https://downloads.sourceforge.net/project/signserver/signserver/4.0/signserver-ce-4.0.0-bin.zip -O signserver-ce-4.0.0-bin.zip
    unzip signserver-ce-4.0.0-bin.zip
    ln -s /opt/signserver/signserver-ce-4.0.0 /opt/signserver/signserver
    sed 's/#database.name=mysql/database.name=mysql/g' /opt/signserver/signserver/conf/signserver_deploy.properties.sample  > /opt/signserver/signserver/conf/signserver_deploy.properties.old01
    sed 's/#includemodulesinbuild=true/includemodulesinbuild=true/g' /opt/signserver/signserver/conf/signserver_deploy.properties.old01 > /opt/signserver/signserver/conf/signserver_deploy.properties
    source /opt/signserver/setenvvars.sh
    /opt/signserver/signserver/bin/ant deploy
    ```

* Open up some ports on the firewall

  ```sh
  firewall-cmd --add-port=8442/tcp
  firewall-cmd --add-port=8442/tcp --permanent
  firewall-cmd --add-port=8443/tcp
  firewall-cmd --add-port=8443/tcp --permanent
  firewall-cmd --add-service https
  firewall-cmd --add-service https --permanent
  ```

* Set the system to redirect port 443 (*normal HTTPS*) to 8442 (SignServer HTTPS).  SignServer does not run as a privileged user (i.e., *root*), so it cannot run on a port lower than 1024.  But we don't want to be confused by messing with a strange *8442* port.
  * Add this line to */etc/rc.local*

    ```sh
    iptables -t nat -A PREROUTING -p tcp --dport 443 -j REDIRECT --to-port 8442
    ```

  * Now execute */etc/rc.local* so the above command runs...

    ```sh
    /etc/rc.local
    ```

* Configure *systemd* - for SignServer automated startup/shutdown.
  * Create a directory named `/etc/signserver`

    ```sh
    mkdir /etc/signserver
    ```

  * Create a file named `/etc/signserver/signserver.conf` and add the following contents:

    ```sh
    APPSRV_HOME=/opt/signserver/wildfly
    SIGNSERVER_NODEID=node1
    SIGNSERVER_HOME=/opt/signserver/signserver
    ```

  * Create a file named `/etc/systemd/system/signserver.service` and add the following contents:

    ```sh
    [Unit]
    Description=SignServer
    After=syslog.target network.target
    Before=httpd.service

    [Service]
    Environment=LAUNCH_JBOSS_IN_BACKGROUND=1
    EnvironmentFile=-/etc/signserver/signserver.conf
    User=signserver
    LimitNOFILE=102642
    PIDFile=/var/run/signserver/signserver.pid
    ExecStart=/opt/signserver/wildfly/bin/standalone.sh
    StandardOutput=null

    [Install]
    WantedBy=multi-user.target
    ```

  * Enable & start the signserver service

    ```sh
    systemctl enable signserver.service
    systemctl start signserver.service
    ```

* At this point, you should be able to access the SignServer web interface by opening a web browser in *tpf-work* (or *tpf-admin* if remoted in via SSH with X forwarded) and go to the following URL:
  * `https://esign.tpf.local/signserver/`

* Now we need to set up SignServer so it can actually sign things.
  * We need to setup a new/blank *cryptotoken*.
    * Create a new directory for it named `/opt/signserver/signserver/conf/keystore`.

      ```sh
      mkdir /opt/signserver/signserver/conf/keystore
      ```

    * Move to the new directory and create a new keystore named *tpfKeystore.p12*.
      * This will ask you for a password for the keystore/cryptotoken.
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is the value for the **_TPF-ESIGNVM-CRYPTOTOKENPASS_** setting.
        * For the next 6 questions just press `ENTER`.  These are for an initial key that will be deleted in the next step.
        * Answer `yes` to the final question.

      ```sh
      cd /opt/signserver/signserver/conf/keystore
      keytool -genkey -alias test -keyalg RSA -keystore tpfKeystore.p12 -validity 10950 -storetype PKCS12
      ```

    * Delete the initial key in the keystore we just created so we have a new/blank cryptotoken.

      ```sh
      keytool -delete -alias test -keystore tpfKeystore.p12
      ```

  * Now import the first keypair we'll use for signing things.  This will be the *default* keypair for your application.  We created this already in a previous section where we created the new *TPF* client CA.  We created one for the *TPF* system (you might have named it for your particular project/brand).  There should be a private keyfile in `/home/caadmin/ca-tpf-esign/private/` named `TPF-Default.key.pem` (or whatever your project/brand is named) and its associated public cert in `/home/caadmin/ca-tpf-esign/newcerts/` named `TPF-Default.cert.pem`.
    * First we must put the keypair into a format which SignServer can understand/import.
      * This will ask you for a password for the export.  Use the same password as the cryptotoken.
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is the value for the **_TPF-ESIGNVM-CRYPTOTOKENPASS_** setting.

      ```sh
      cd /home/caadmin/ca-tpf-esign
      openssl pkcs12 -export -name default -in newcerts/TPF-Default.cert.pem -inkey private/TPF-Default.key.pem > private/TPF-Default.p12
      ```

    * Next import that keypair into our SignServer cryptotoken:
      * This will ask for the password for the cryptotoken and the export file.  These are both the same password.

      ```sh
      cd /opt/signserver/signserver/conf/keystore
      keytool -importkeystore -srckeystore /home/caadmin/ca-tpf-esign/private/TPF-Default.p12 -destkeystore tpfKeystore.p12 -srcstoretype pkcs12
      ```

  * Create a new *SignServer* *worker* with the cryptotoken information.
    * Create a new file named `/opt/signserver/signserver/conf/tpfCryptoToken.properties` with the following contents:
      * Replace the value of **_TPF-ESIGNVM-CRYPTOTOKENPASS_** with the appropriate value below.
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is the value for the **_TPF-ESIGNVM-CRYPTOTOKENPASS_** setting.
 
      ```
      WORKERGENID1.TYPE=CRYPTO_WORKER
      WORKERGENID1.IMPLEMENTATION_CLASS=org.signserver.server.signers.CryptoWorker
      WORKERGENID1.CRYPTOTOKEN_IMPLEMENTATION_CLASS=org.signserver.server.cryptotokens.KeystoreCryptoToken
      WORKERGENID1.KEYSTORETYPE=PKCS12
      WORKERGENID1.KEYSTOREPASSWORD=TPF-ESIGNVM-CRYPTOTOKENPASS
      WORKERGENID1.NAME=TPFCryptoToken
      WORKERGENID1.KEYSTOREPATH=/opt/signserver/signserver/conf/keystore/tpfKeystore.p12
      WORKERGENID1.AUTHTYPE=NOAUTH
      ```

    * Make *SignServer* aware of this new worker.
      * Before we do so we need to ensure we've got some necessary environmental variables set up.
      * After completion, this should note a new *worker number*, which in our case should be **1**.  Please make a note of it.  We will also be able to reference it by the name **TPFCryptoToken**.

      ```sh
      source /opt/signserver/setenvvars.sh
      /opt/signserver/signserver/bin/signserver setproperties /opt/signserver/signserver/conf/tpfCryptoToken.properties
      ```

  * Next we will create a new *SignServer* *worker* used to sign PDFs with the default project keypair.
    * Create a new file named `/opt/signserver/signserver/conf/tpfPdf-System-Default.properties` with the following contents:

      ```
      # General properties
      WORKERGENID1.TYPE=PROCESSABLE
      WORKERGENID1.IMPLEMENTATION_CLASS=org.signserver.module.pdfsigner.PDFSigner
      WORKERGENID1.NAME=PDFSigner-System-Default
      WORKERGENID1.AUTHTYPE=NOAUTH
      # Crypto token
      WORKERGENID1.CRYPTOTOKEN=TPFCryptoToken
      # default below references an alias/name in the above crypto token
      WORKERGENID1.DEFAULTKEY=default
      # Signature Properties
      WORKERGENID1.REASON=Officially issued document
      WORKERGENID1.LOCATION=USA
      WORKERGENID1.DIGESTALGORITHM=SHA1
      # Signature Visibility
      WORKERGENID1.ADD_VISIBLE_SIGNATURE = False
      ```

    * Make *SignServer* aware of this new worker and then activate it.

      ```sh
      /opt/signserver/signserver/bin/signserver setproperties /opt/signserver/signserver/conf/tpfPdf-System-Default.properties
      /opt/signserver/signserver/bin/signserver reload PDFSigner-System-Default
      ```

* Finally we can test all this out by signing a sample PDF with our *TPF* default PDF signer keypair!
  * Run the following command to create a signed version of a sample PDF included with *SignServer*.
    * Note that this command can be used to sign (*in theory*) any PDF you supply it!

    ```sh
    /opt/signserver/signserver/bin/signclient signdocument -workername PDFSigner-System-Default -infile /opt/signserver/signserver/res/test/pdf/sample.pdf -outfile /tmp/sample_SIGNED_BY_TPF.pdf
    ```

  * There should now be a file named `/tmp/sample_SIGNED_BY_TPF.pdf`.
    * If you transfer this file to another computer, outside of IMSFAY (via *tpf-admin*), which has a working copy of *Adobe Acrobat PDF Reader*, then you should be able to verify the signature of this PDF.
      * First you will need to install the *TPF* Client CA chain certificate into *Adobe Acrobat PDF Reader*.  The instructions for doing this are in the [appendix](Track2-Install-Details-Part-3#certimport).
      * After that is done you can open the signed PDF in the PDF reader.  It should show you the signature is valid.  You may also open the *Signature Panel* and it will display further information regarding the signature!

* Create a new directory for client signature pictures
  * Pictures of client signatures should be placed here if you want them included visually on signed PDFs - for both *electronic signature* **AND** *digital signature*.

  ```sh
  mkdir /opt/signserver/signserver/conf/signatures
  ```

* At this point you can now add additional clients to SignServer at-will.  For instructions on how to do this, see the [appendix](Track2-Install-Details-Part-3#addpdfsigner).

[Return to TOC](#toc)


<a name="tpffiles"/></a>
## Create TPF File Storage VM

⚠ **_IMPORTANT NOTE!_**  If you do not wish to create a separate VM for file storage, then all steps related to *tpf-files* are **optional**!!

The TPF File Storage VM provides file storage services to *tpf-primary*.  

[Return to TOC](#toc)


<a name="tpffiles_clone"/></a>
### Clone stock CentOS HVM to new TPF File Storage VM

* From a terminal in *Dom0*:
  * Clone the new HVM named *tpf-files* from *tpf-stock_centos_7*

      ```sh
      qvm-clone tpf-stock_centos_7 tpf-files
      ```

  * Set the HVM's firewall to *tpf-firewall* and set the HVM label.

      ```sh
      qvm-prefs -s tpf-files netvm tpf-firewall
      qvm-prefs -s tpf-files label gray
      ```

  * Get the IP address for the new VM:

      ```sh
      qvm-ls -n tpf-files
      ```

    * The IP address is in the *ip* column
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-FILESVM-IP_** setting value.
  * Start the HVM manually (unless you are going to reboot)

      ```sh
      qvm-start tpf-files
      ```

[Return to TOC](#toc)


<a name="tpffiles_net"/></a>
### Configure networking / hostname / hosts

* From within the HVM, log in as the *root* user and perform the following operations.
  * Change the user passwords
    * Because we just cloned the *stock CentOS 7 HVM*, The *root* and *tpf* user passwords are the same as those used in that HVM (*stock CentOS 7 HVM*).
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), these are the values for the **_TPF-STOCKVM-ROOTPASS_** and **_TPF-STOCKVM-TPFPASS_** settings.
    * Change these passwords:
      * `passwd root`
        * ⛔⚠ **_IMPORTANT NOTE!_ DO NOT USE THE SAME PASSWORDS!  Each and every VM password should be unique.  Use established best practices here.**
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-FILESVM-ROOTPASS_** setting value.
      * `passwd tpf`
        * ⛔⚠ **_IMPORTANT NOTE!_ DO NOT USE THE SAME PASSWORDS!  Each and every VM password should be unique.  Use established best practices here.**
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), write this down for the **_TPF-FILESVM-TPFPASS_** setting value.
  * Change the hostname
    * Run the `nmtui` command.  Choose the option to *Set system hostname*.
      * Set the hostname to *files.tpf.local*
  * Change the IP address
    * Run the `nmtui` command again.  Choose the option to *Edit a connection*. 
      * Choose the connection *eth0* and then *Edit...*.
      * Change the IP address to the address we found above.  
        * In *IPv4 CONFIGURATION* in *Addresses*
          * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), use the value for the **_TPF-FILESVM-IP_** setting.
          * ⚠ *Ensure to append `/32` to the end of the IP Address!*
            * ⛔ NOT `/24`, otherwise Qubes networking will have issues!
        * The other information should remain the same.
  * Update the */etc/hosts* file
    * Edit the */etc/hosts* file
      * Change the line for *stock.tpf.local*
        * Change the hostname from *stock* to *files* (should be done twice on that line, for each instance of the hostname *stock*).
        * Change the IP address to what we just set up.
      * Also add a new line for the following HVMs:
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), use the referenced values.

          ```
          TPF-PRIMARYVM-IP  primary.tpf.local primary
          TPF-ADMINVM-IP  admin.tpf.local admin
          TPF-ESIGNVM-IP  esign.tpf.local esign
          ```

* Now reboot the DB HVM.  
  * ⚠ Qubes doesn't actually allow VMs to be automatically rebooted, so just shut it down, then you'll have to start it again manually.

[Return to TOC](#toc)


<a name="tpffiles_worknet"/></a>
### Enable networking between *tpf-files*, *tpf-admin*, *tpf-primary*, *tpf-esign*, and *tpf-work*.

We're going to enable *tpf-admin*, *tpf-work*, *tpf-primary*, and *tpf-esign* to talk to *tpf-files*.

* Start a new terminal in *tpf-firewall*.
* Edit the file */rw/config/qubes-firewall-user-script*
  * Add the following rules:
    * Don't forget to replace the values for **TPF-WORKVM-IP**, **TPF-PRIMARYVM-IP**, **TPF-ADMINVM-IP**, **TPF-ESIGNVM-IP**, and **TPF-FILESVM-IP** below!
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), use the referenced values.

        ```sh
        # Allow tpf-work and tpf-files to talk to each other.
        iptables -I FORWARD 2 -s TPF-WORKVM-IP -d TPF-FILESVM-IP -j ACCEPT
        iptables -I FORWARD 2 -s TPF-FILESVM-IP -d TPF-WORKVM-IP -j ACCEPT
        # Allow tpf-primary and tpf-files to talk to each other.
        iptables -I FORWARD 2 -s TPF-PRIMARYVM-IP -d TPF-FILESVM-IP -j ACCEPT
        iptables -I FORWARD 2 -s TPF-FILESVM-IP -d TPF-PRIMARYVM-IP -j ACCEPT
        # Allow tpf-admin and tpf-files to talk to each other.
        iptables -I FORWARD 2 -s TPF-ADMINVM-IP -d TPF-FILESVM-IP -j ACCEPT
        iptables -I FORWARD 2 -s TPF-FILESVM-IP -d TPF-ADMINVM-IP -j ACCEPT
        # Allow tpf-esign and tpf-files to talk to each other.
        iptables -I FORWARD 2 -s TPF-ESIGNNVM-IP -d TPF-FILESVM-IP -j ACCEPT
        iptables -I FORWARD 2 -s TPF-FILESVM-IP -d TPF-ESIGNVM-IP -j ACCEPT
        ```

* Now run the */rw/config/qubes-firewall-user-script* script to enable the rules right now for the current session, as this file only runs on bootup.

    ```sh
    sudo /rw/config/qubes-firewall-user-script
    ```

* The *tpf-files* VM and *tpf-primary*, *tpf-work*, *tpf-esign* and *tpf-admin* HVMs should now to be able to talk to each other.
* Next we want to add a hostname entry in */etc/hosts* on *tpf-work*, *tpf-admin*, *tpf-esign*, and *tpf-primary* for *tpf-db*.
  * Repeat the following directions on each of the above mentioned HVMs (except *tpf-files* itself):
  * From a terminal in the appropriate HVM edit the */etc/hosts* file.
    * Add a line like the following:
      * Don't forget to replace the value for **TPF-FILESVM-IP** below!
        * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is the **_TPF-FILESVM-IP_** setting value.

        ```
        TPF-FILESVM-IP  files.tpf.local files
        ```

[Return to TOC](#toc)


<a name="tpffiles_autostart"/></a>
### Enable VM autostart on boot and crash

Because this VM is custom we need a custom way to have it automatically start on boot, restart automatically on failure/crash, and shutdown properly.  We can achieve this via *systemd*.  

* In a terminal in *dom0*:
  * Run these commands:

    ```sh
    sudo cp /usr/lib/systemd/system/tpf-proxy-hvm-startup.service /usr/lib/systemd/system/tpf-files-hvm-startup.service
    sudo cp /usr/lib/systemd/system/tpf-proxy-hvm-startup.timer /usr/lib/systemd/system/tpf-files-hvm-startup.timer
    sudo cp /usr/lib/systemd/user/tpf-proxy-hvm-shutdown.service /usr/lib/systemd/user/tpf-files-hvm-shutdown.service
    ```
  * Now edit the new files we just created and replace **every** instance of the word **proxy** with **files**.
    * **_IMPORTANT NOTE:_**  Ensure to do this completely and accurately for **ALL** instances of the word **proxy**!
    * Files to edit:
      * /usr/lib/systemd/system/tpf-files-hvm-startup.service
      * /usr/lib/systemd/system/tpf-files-hvm-startup.timer
      * /usr/lib/systemd/user/tpf-files-hvm-shutdown.service

  * Then enable these service using this command:
    * ⛔⚠ **_IMPORTANT NOTE!_**  These commands should be executed in the *dom0* terminal when **NOT** in **sudo** nor **su** mode (*i.e., not as root or a user with elevated privileges*)!  This is because the second command needs to run as the *tpfadmin* user itself.

      ```sh
      systemctl enable tpf-files-hvm-startup.timer
      systemctl --user enable tpf-files-hvm-shutdown
      systemctl --user start tpf-files-hvm-shutdown
      ```

[Return to TOC](#toc)


<a name="tpffiles_service"/></a>
### Set up File Storage Service

⛔⚠ **_IMPORTANT NOTE!_**  This section is NOT complete!!!

For our file storage server we're going to use *NFS*.  NFS enables us to easily set up sharable directories between our VMs.

* Start a terminal in *tpf-files* as the root user.
* Run these commands to install and enable NFS:

  ```sh
  yum -y install nfs-utils nfs-utils-lib
  systemctl enable rpcbind
  systemctl enable nfs-server
  systemctl enable nfs-lock
  systemctl enable nfs-idmap
  systemctl start rpcbind
  systemctl start nfs-server
  systemctl start nfs-lock
  systemctl start nfs-idmap
  ```

* Run the following commands to create and setup the `/var/nfsshare` directory, which is the top-level directory where all shared directories will be stored.

  ```sh
  mkdir /var/nfsshare
  chmod 777 /var/nfsshare
  chown nfsnobody:nfsnobody /var/nfsshare
  ```

* Now create a file named `/etc/exports` and add the following contents:

  ```sh
  /var/nfsshare     -sync,rw,all_squash primary.tpf.local esign.tpf.local
  ```

  * This specifies the following:
    * That we're exporting the */var/nfsshare* directory
    * We're requesting the following options for all servers on this line:
      * **_NOTE:_**  The hyphen in this instances does not mean **NOT**, it simply means that we want everything that follows to be applied to the rest of the servers named on this line.
      * *sync* - All transfers to disk are committed to disk before the request is completed.
      * *rw* - Allow read/write access
      * *all_squash* - Use a single user for all requests
        * Why?  Because our file server is hidden from public view and is only allowed to be accessed from the VMs we've specified.  This is one of the benefits of using our *Qubes*-based VM approach!
    * We want this applied to the following servers:
      * *primary.tpf.local* - Our primary project server.
      * *esign.tpf.local* - (*if applicable*) Our digital signature server, for signing files.

* Edit the file `/etc/idmapd.conf` and uncomment the following lines in the *[Mapping]* section...
  * Uncomment them by removing the *pound sign/hashtag* (*#*) from in front of them.

  ```
  Nobody-User = nobody
  Nobody-Group = nobody
  ```

* Open the necessary ports on the firewall:

  ```sh
  firewall-cmd --add-service=nfs
  firewall-cmd --add-service=nfs --permanent 
  firewall-cmd --add-service=mountd
  firewall-cmd --add-service=mountd --permanent 
  firewall-cmd --add-service=rpc-bind
  firewall-cmd --add-service=rpc-bind --permanent
  ```

* Finally, restart the NFS server:

  ```sh
  systemctl restart nfs-server
  ```

* Next we need to set up access to NFS from our clients.  These instructions need to be run on both *tpf-primary* **AND** *tpf-esign* (if you're using digital signatures), as well as any other VMs which need access to shared file storage.
  * Open a terminal in the target VM and become the root user...
  * Run these commands to install the NFS software, create a mount point, and automate the connection upon reboot.

    ```sh
    yum -y install nfs-utils nfs-utils-lib
    mkdir -p /mnt/nfsshare
    ```

  * Edit the file `/etc/fstab` and add the following line to the end of the file:

    ```
    files:/var/nfsshare                       /mnt/nfsshare           nfs     defaults        0 0
    ```

  * Edit the file `/etc/idmapd.conf` and uncomment the following lines in the *[Mapping]* section...
    * Uncomment them by removing the *pound sign/hashtag* (*#*) from in front of them.

    ```
    Nobody-User = nobody
    Nobody-Group = nobody
    ```

  * If this client is a webserver then run this command to tell SELinux to allow the *httpd* process to use NFS.

    ```sh
    setsebool -P httpd_use_nfs=1
    ```

  * Now mount the new NFS connection

    ```sh
    mount -a
    ```

* You should now be able to create a file in the */mnt/nfsshare* directory then log into *tpf-files* and see it in the */var/nfsshare* directory!
* Repeat this process for all target VMs you wish to enable shared files with. 


[Return to TOC](#toc)




<a name="tpfbackups"/></a>
## Create automated backups from VMs to *tpf-admin*

Since our *TPF* server has a lot of stuff going on, it'd be nice to be able to create an automated backup strategy.  All VMs which need to backup their important data can do so by sending it to *tpf-admin* periodically.  Basically what we'll do is create a user on *tpf-admin* for each VM, then have each VM send their backup to that user via *SCP/SSH*.

Since we're going to be allowing logins from VMs to *tpf-admin*, we'll want to restrict them as much as possible.    Therefore we're going to set up a user group on *tpf-admin* named *sftponly*.  Any user who is a member of this group will only be able to use*sftp*, and NOT *SSH* nor *SCP* and will further be limited via [chroot](https://en.wikipedia.org/wiki/Chroot) to their home directory.  This should help create a more controlled environment.

* **_NOTE:_** Helpful information taken from:
  * [https://serverfault.com/questions/83856/allow-scp-but-not-actual-login-using-ssh](https://serverfault.com/questions/83856/allow-scp-but-not-actual-login-using-ssh)
  * [https://debian-administration.org/article/590/OpenSSH_SFTP_chroot_with_ChrootDirectory](https://debian-administration.org/article/590/OpenSSH_SFTP_chroot_with_ChrootDirectory)

The first thing we need to do is modify *SSH* on *tpf-admin* to put these restrictions in place:
* On *tpf-admin* as the *root* user:
  * Add the *sftponly* group:
    * `groupadd sftponly`
  * Edit the file */etc/ssh/sshd_config*
    * Find this line:
      * `Subsystem  sftp    /usr/libexec/openssh/sftp-server`
    * Change it to:
      * `Subsystem   sftp    internal-sftp`
    * Add the following to the end of the file:

      ```
      Match group sftponly
          ChrootDirectory /home/%u
          X11Forwarding no
          AllowTcpForwarding no
          ForceCommand internal-sftp -u 0077 -d /uploads
          PasswordAuthentication no
      ```

  * Restart the *SSH* service
    * `systemctl restart sshd`

[Return to TOC](#toc)


<a name="tpfbackups_kc"/></a>
### Backup *tpf-keycloak* 

On *tpf-keycloak* we're interested in backing up the Keycloak DB.  Keycloak provides a method to export the DB to a set of files.  These files can then easily be archived.

[Return to TOC](#toc)


<a name="tpfbackups_kc_prereq"/></a>
#### *tpf-keycloak* prerequisite work

* Create *backup-keycloak* user on *tpf-admin*
  * On *tpf-admin*, as the *root* user:

    ```sh
    useradd backup-keycloak -g sftponly -s /bin/false
    chown -R root.sftponly /home/backup-keycloak/
    chmod g+x /home/backup-keycloak/
    mkdir /home/backup-keycloak/uploads
    chown backup-keycloak.sftponly /home/backup-keycloak/uploads/
    ```

* Create *tpfbackup* user on *tpf-keycloak*
  * On *tpf-keycloak*, as the *root* user:

    ```sh
    useradd tpfbackup
    ```
* Install the *fwknop* software:
  * `yum -y install fwknop`
* Now we need to create a *fwknop* key to enable *tpf-keycloak* to access *tpf-admin*.
  * We want to do this as the new *tpfbackup* user, so let's become that user:
    * `su tpfbackup`
  * Execute this commands:
    * Don't forget to replace the values for **TPF-KCVM-IP** below!
      * `fwknop -A tcp/22 -a TPF-KCVM-IP -D admin --key-gen --use-hmac --save-rc-stanza`
  * The keys are saved in */home/tpfbackup/.fwknoprc* in the `KEY_BASE64` and `HMAC_KEY_BASE64` lines.
  * These lines now need to be copied and added to the file */etc/fwknop/access.conf* on *tpf-admin*.
    * This procedure is covered in a previous section.  If you do not recall how to do this, please see the appropriate section above.
    * Don't forget to restart the *fwknopd* service afterwards!
* Set up SSH keys for password-less login from *tpfbackup* user on *tpf-keycloak* to *backup-keycloak* user on *tpf-admin*.
  * First generate key on *tpf-keycloak*, still as the *tpfbackup* user.
    * `mkdir ~/.ssh;chmod 700 ~/.ssh;ssh-keygen -t rsa -f ~/.ssh/id_rsa -P ""`
  * Unfortunately we can not use the *ssh-copy-id* program to copy our key to *tpf-admin*.  We set up the *backup-keycloak* user on *tpf-admin* to use *sftp* only, and severely restricted what this user can do.
    * However, we can manually copy the key.
      * Still on *tpf-keycloak*, edit the file *~/.ssh/id_rsa.pub*, and copy it's contents.
      * Next log into *tpf-admin* as the *root* user.
        * This procedure has been covered in previous sections above.  You can use the *fwknop* knock and log in as the *tpf* user, then *su* to become *root*, or you can use whatever other method you prefer.
      * Issue these commands:

        ```sh
        mkdir /home/backup-keycloak/.ssh
        touch /home/backup-keycloak/.ssh/authorized_keys
        chown -R backup-keycloak.sftponly /home/backup-keycloak/.ssh
        ```

      * Edit the file */home/backup-keycloak/.ssh/authorized_keys* and paste the contents of the *id_rsa* file we just copied from *tpf-keycloak*.
    * Before we can continue we must make sure this VM has the *tpf-admin* VMs SSH key fingerprint, otherwise the next step will not work.  To do so we're going to attempt to SSH to *tpf-admin*, but we're not going to complete the process.  Simply run the commands below, then, when it asks *Are you sure you want to continue connecting*, type in `yes` and press `ENTER`.

        ```sh
        cd
        fwknop -n admin        
        ssh tpf@admin
        ```

    * We should now be able to *sftp* (**NOT SSH *NOR* SCP!**)without a password from the *tpfbackup* user on *tpf-keycloak* to *tpf-admin* as the *backup-keycloak* user.
      * On *tpf-keycloak* as the *tpfbackup* user:

        ```sh
        fwknop -n admin
        sftp backup-keycloak@admin
        ```

      * Another test:

        ```sh
        date > test
        fwknop -n admin
        echo "mput test" | sftp backup-keycloak@admin
        ```

        * After running this test, the file *test* should now be on *tpf-admin* in the */home/backup-keycloak/uploads* directory.


* **NOTES:** 
  * As mentioned above, you can not use *SSH* nor *SCP* for the *backup-keycloak* user on *tpf-admin*.  
    * You may only use *SFTP*!
  * You must use *fwknop* to send a *knock* to *tpf-admin* before attempting to *sftp*.
  * *SFTP* on *tpf-admin* has been restricted to the users *uploads* subdirectory.
    * The user is automatically placed in this directory upon login (*/home/backup-keycloak/uploads*)

* Next let's create an automated method of transferring files from *tpf-keycloak* to *tpf-admin*.
  * On *tpf-keycloak* as the *tpfbackup* user:

    ```sh
    cd
    mkdir upload_ready upload_temp
    chmod 700 upload_ready upload_temp
    ```

 * Create a new new script named */home/tpfbackup/tpfbackup.sh* and add the following contents to it:

    ```
    #!/bin/bash
    
    tpfbkdir="/home/tpfbackup/upload_ready"
    
    if test -d $tpfbkdir
    then
        cd $tpfbkdir
    
        fl=`ls -c1d * 2>/dev/null`
        for fn in $fl
        do
            # Echo date for logging purposes.
            date
    
            # FILES
            if test -f $fn
            then
                # Send a "knock", then wait a couple of seconds to ensure it worked.
                fwknop -n admin
                sleep 5
    
                echo "mput ""$fn" | sftp backup-keycloak@admin
                if test $? -eq 0
                then
                    \rm -f "$tpfbkdir""/""$fn"
                fi
            fi
    
            # DIRECTORIES
            # Due to strange sftp issue, directories can not be recursively
            # transferred unless the directory already exists on the other
            # end!  But subdirectories will copy OK... weird.
            if test -d $fn
            then
                # Send a "knock", then wait a couple of seconds to ensure it worked.
                fwknop -n admin
                sleep 5
    
                echo "mkdir ""$fn" | sftp backup-keycloak@admin
                echo "mput -r ""$fn" | sftp backup-keycloak@admin
                if test $? -eq 0
                then
                    \rm -rf "$tpfbkdir""/""$fn""/"
                fi
            fi
        done
    fi
    ```

  * Make the file executable
    * `chmod 700 /home/tpfbackup/tpfbackup.sh`
  * We want to automate it so this script runs every hour via *cron*.
    * `crontab -e`
    * This will open a text editor.
    * Add this line:
    
      ```
      55 * * * * /home/tpfbackup/tpfbackup.sh 1>>/home/tpfbackup/tpfbackup.log 2>>/home/tpfbackup/tpfbackup.log
      ```
    * Save the file.
  * So what exactly did we just do?
    * We created a script on *tpf-keycloak* to automatedly *sftp* anything in the */home/tpfbackup/upload_ready* directory to *tpf-admin* in the */home/backup-keycloak/uploads* directory, then remove it from *tpf-keycloak*.
    * This script runs at 55 minutes past the hour, every hour.  
      * i.e., *10:55*, *11:55*, *12:55*, etc...
      * *WHY 55?*  We don't want it to run at the start of the hour, as our backup script(s) will probably run then.  This allows time (55 minutes) for the backup script to run to run.
    * We created a temp directory named */home/tpfbackup/upload_temp*.
      * This is a *staging* area of sorts.
      * When creating the backup files themselves, place them into this directory first.  That way they won't be copied accidentally by the *tpfbackup.sh* script!  Once the backup process is complete, then move the file to *upload_ready*.
    * ⛔⚠ **_IMPORTANT NOTE:_** Ensure to set the file ownership on any backup files you create in *upload_ready* as *tpfbackup:tpfbackup*!  Otherwise the script may not be able to see, copy, and/or remove the files!
      * `chown -R tpfbackup:tpfbackup /home/tpfbackup/upload_ready/*` 

[Return to TOC](#toc)


<a name="tpfbackups_kc_backup"/></a>
#### Keycloak backup

Now that we have an automated process in place to get the backup files on *tpf-keycloak* to *tpf-admin*, we can create a method to backup Keycloak.

Keycloak is strange in that in order to back it up, it can't actually be running.  BUT, to do backups, you have to start Keycloak with some special arguments.  Then, you have to stop Keycloak, then start it again without those arguments in order for it to work once again as normal.

What we can do is modify the Keycloak systemd scripts to recognize a special environmental variable.  If that variable is set to a certain value, then Keycloak will be triggered with the arguments needed for backup/export.

⛔⚠📌 **NOTE:  The following may only actually backup the Keycloak *master* realm and not the *TPF*, nor any other, realms!  This needs further research!**  *You may instead just want to backup all of the /opt/keycloak directory (while Keycloak is shutdown).*

* On *tpf-keycloak* as the *root* user:
  * Edit /etc/systemd/system/keycloak.service
    * Find this line:
      * `ExecStart=/opt/keycloak/bin/launch.sh $WILDFLY_MODE $WILDFLY_CONFIG $WILDFLY_BIND`
    * Add $WILDFLY_BACKUP to the end of it.
      * `ExecStart=/opt/keycloak/bin/launch.sh $WILDFLY_MODE $WILDFLY_CONFIG $WILDFLY_BIND $WILDFLY_BACKUP`
  * Save the file, then run this command to tell systemd you've changed the file:
    * `systemctl daemon-reload`
  * Edit /opt/keycloak/bin/launch.sh
    * Find this line:
      * `$WILDFLY_HOME/bin/standalone.sh -c $2 -b $3`
    * Replace that one line with the following lines:

      ```sh
      if test $# -eq 4
      then
          if test "$4" -eq "1"
          then
              mkdir $WILDFLY_HOME/backups 1>/dev/null 2>/dev/null
              bkdir="$WILDFLY_HOME""/backups/"`date +%Y%m%d%H%M%S`"_keycloak"
              $WILDFLY_HOME/bin/standalone.sh -c $2 -b $3 -Dkeycloak.migration.action=export -Dkeycloak.migration.provider=dir -Dkeycloak.migration.dir="$bkdir"
          fi
      else
          $WILDFLY_HOME/bin/standalone.sh -c $2 -b $3
      fi
      ```
  * Create a script named */opt/keycloak/keycloak_backup.sh* and add the following contents:
    * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), use the value for the **_TPF-KCVM-BKUPMYSQLPASS_** setting.

    ```sh
    # Stop keycloak
    systemctl stop keycloak
    # Set the environmental var we use to trigger a keycloak backup
    systemctl set-environment WILDFLY_BACKUP=1
    # Start keycloak.  It should make a backup.
    systemctl start keycloak
    # If running this script automatedly, extend the sleep time below to 60 for safety?  i.e., as time goes on for BIG DB...
    sleep 30
    # Stop keycloak
    systemctl stop keycloak

    # Backup the keycloak MySQL database
    dbbkupfile='/opt/keycloak/backups/keycloak_db_'`date +%Y%m%d%H%M%S`'.sql'
    mysqldump -u tpfbackup -pTPF-KCVM-BKUPMYSQLPASS keycloak > $dbbkupfile
    gzip $dbbkupfile

    # Backup the entire keycloak directory
    # ENSURE TO USE -h AS /opt/keycloak ITSELF IS A SYMLINK
    tar -czhf '/home/tpfbackup/upload_ready/keycloak_'`date +%Y%m%d%H%M%S`.tar.gz /opt/keycloak
    # Unset the env var we used to trigger a keycloak backup
    systemctl set-environment WILDFLY_BACKUP=0
    systemctl unset-environment WILDFLY_BACKUP
    # Start keycloak again as normal.
    systemctl start keycloak

    # Now copy any resulting backups to our tpfbackup backup directory.
    mv /opt/keycloak/backups/* /home/tpfbackup/upload_ready/
    # Fix the permissions on the tpfbackup files.
    chown -R tpfbackup:tpfbackup /home/tpfbackup/upload_temp
    chown -R tpfbackup:tpfbackup /home/tpfbackup/upload_ready
    ```

    * **You may modify this script to suit your specific needs!!!**
  * Make the file executable
    * `chmod 700 /opt/keycloak/keycloak_backup.sh`

  * Make sure this script runs every morning.
    * Add the following to */etc/crontab*:

      ```
      00 01 *  *  * root /opt/keycloak/keycloak_backup.sh
      ```

    * Now restart crond

      ```sh
      systemctl restart crond
      ```

We should now have a script which runs at 1AM every night (or whenever you set it to).  That script will make a backup of the Keycloak database as well as all keycloak files in /opt/keycloak.  Then, at 55 minutes past the hour, that backup file should be automatically moved to the *tpf-admin* VM in the */home/backup-keycloak/uploads* directory.

[Return to TOC](#toc)


<a name="tpfbackups_primary"/></a>
### Backup *tpf-primary* 

On *tpf-primary* we're interested in backing up the */var/www* directory, as your project will likely either go here (or */var/www/html/*).  This process is nearly the same as we did for *tpf-keycloak*.

[Return to TOC](#toc)


<a name="tpfbackups_primary_prereq"/></a>
#### *tpf-primary* prerequisite work

* Create *backup-primary* user on *tpf-admin*
  * On *tpf-admin*, as the *root* user:

    ```sh
    useradd backup-primary -g sftponly -s /bin/false
    chown -R root.sftponly /home/backup-primary/
    chmod g+x /home/backup-primary/
    mkdir /home/backup-primary/uploads
    chown backup-primary.sftponly /home/backup-primary/uploads/
    ```

* Create *tpfbackup* user on *tpf-primary*
  * On *tpf-primary*, as the *root* user:

    ```sh
    useradd tpfbackup
    ```

* Install the *fwknop* software:
  * `yum -y install fwknop`
* Now we need to create a *fwknop* key to enable *tpf-primary* to access *tpf-admin*.
  * We want to do this as the new *tpfbackup* user, so let's become that user:
    * `su tpfbackup`
  * Execute this commands:
    * Don't forget to replace the values for **TPF-PRIMARYVM-IP** below!
      * `fwknop -A tcp/22 -a TPF-PRIMARYVM-IP -D admin --key-gen --use-hmac --save-rc-stanza`
  * The keys are saved in */home/tpfbackup/.fwknoprc* in the `KEY_BASE64` and `HMAC_KEY_BASE64` lines.
  * These lines now need to be copied and added to the file */etc/fwknop/access.conf* on *tpf-admin*.
    * This procedure is covered in a previous section.  If you do not recall how to do this, please see the appropriate section above.
    * Don't forget to restart the *fwknopd* service afterwards!
* Set up SSH keys for password-less login from *tpfbackup* user on *tpf-primary* to *backup-primary* user on *tpf-admin*.
  * First generate key on *tpf-primary*, still as the *tpfbackup* user.
    * `mkdir ~/.ssh;chmod 700 ~/.ssh;ssh-keygen -t rsa -f ~/.ssh/id_rsa -P ""`
  * Unfortunately we can not use the *ssh-copy-id* program to copy our key to *tpf-admin*.  We set up the *backup-primary* user on *tpf-admin* to use *sftp* only, and severely restricted what this user can do.
    * However, we can manually copy the key.
      * Still on *tpf-primary*, edit the file *~/.ssh/id_rsa.pub*, and copy it's contents.
      * Next log into *tpf-admin* as the *root* user.
        * This procedure has been covered in previous sections above.  You can use the *fwknop* knock and log in as the *tpf* user, then *su* to become *root*, or you can use whatever other method you prefer.
      * Issue these commands:

        ```sh
        mkdir /home/backup-primary/.ssh
        touch /home/backup-primary/.ssh/authorized_keys
        chown -R backup-primary.sftponly /home/backup-primary/.ssh
        ```

      * Edit the file */home/backup-primary/.ssh/authorized_keys* and paste the contents of the *id_rsa* file we just copied from *tpf-primary*.
    * Before we can continue we must make sure this VM has the *tpf-admin* VMs SSH key fingerprint, otherwise the next step will not work.  To do so we're going to attempt to SSH to *tpf-admin*, but we're not going to complete the process.  Simply run the commands below, then, when it asks *Are you sure you want to continue connecting*, type in `yes` and press `ENTER`.

        ```sh
        cd
        fwknop -n admin        
        ssh tpf@admin
        ```

    * We should now be able to *sftp* (**NOT SSH *NOR* SCP!**)without a password from the *tpfbackup* user on *tpf-primary* to *tpf-admin* as the *backup-primary* user.
      * On *tpf-primary* as the *tpfbackup* user:

        ```sh
        fwknop -n admin
        sftp backup-primary@admin
        ```

      * Another test:

        ```sh
        date > test
        fwknop -n admin
        echo "mput test" | sftp backup-primary@admin
        ```

        * After running this test, the file *test* should now be on *tpf-admin* in the */home/backup-primary/uploads* directory.


* **NOTES:** 
  * As mentioned above, you can not use *SSH* nor *SCP* for the *backup-primary* user on *tpf-admin*.  
    * You may only use *SFTP*!
  * You must use *fwknop* to send a *knock* to *tpf-admin* before attempting to *sftp*.
  * *SFTP* on *tpf-admin* has been restricted to the users *uploads* subdirectory.
    * The user is automatically placed in this directory upon login (*/home/backup-primary/uploads*)

* Next let's create an automated method of transferring files from *tpf-primary* to *tpf-admin*.
  * On *tpf-primary* as the *tpfbackup* user:

    ```sh
    cd
    mkdir upload_ready upload_temp
    chmod 700 upload_ready upload_temp
    ```

 * Create a new new script named */home/tpfbackup/tpfbackup.sh* and add the following contents to it:

    ```
    #!/bin/bash
    
    tpfbkdir="/home/tpfbackup/upload_ready"
    
    if test -d $tpfbkdir
    then
        cd $tpfbkdir
    
        fl=`ls -c1d * 2>/dev/null`
        for fn in $fl
        do
            # Echo date for logging purposes.
            date
    
            # FILES
            if test -f $fn
            then
                # Send a "knock", then wait a couple of seconds to ensure it worked.
                fwknop -n admin
                sleep 5
    
                echo "mput ""$fn" | sftp backup-primary@admin
                if test $? -eq 0
                then
                    \rm -f "$tpfbkdir""/""$fn"
                fi
            fi
    
            # DIRECTORIES
            # Due to strange sftp issue, directories can not be recursively
            # transferred unless the directory already exists on the other
            # end!  But subdirectories will copy OK... weird.
            if test -d $fn
            then
                # Send a "knock", then wait a couple of seconds to ensure it worked.
                fwknop -n admin
                sleep 5
    
                echo "mkdir ""$fn" | sftp backup-primary@admin
                echo "mput -r ""$fn" | sftp backup-primary@admin
                if test $? -eq 0
                then
                    \rm -rf "$tpfbkdir""/""$fn""/"
                fi
            fi
        done
    fi
    ```

  * Make the file executable
    * `chmod 700 /home/tpfbackup/tpfbackup.sh`
  * We want to automate it so this script runs every hour via *cron*.
    * `crontab -e`
    * This will open a text editor.
    * Add this line:
    
      ```
      55 * * * * /home/tpfbackup/tpfbackup.sh 1>>/home/tpfbackup/tpfbackup.log 2>>/home/tpfbackup/tpfbackup.log
      ```
    * Save the file.
  * So what exactly did we just do?
    * We created a script on *tpf-primary* to automatedly *sftp* anything in the */home/tpfbackup/upload_ready* directory to *tpf-admin* in the */home/backup-primary/uploads* directory, then remove it from *tpf-primary*.
    * This script runs at 55 minutes past the hour, every hour.  
      * i.e., *10:55*, *11:55*, *12:55*, etc...
      * *WHY 55?*  We don't want it to run at the start of the hour, as our backup script(s) will probably run then.  This allows time (55 minutes) for the backup script to run to run.
    * We created a temp directory named */home/tpfbackup/upload_temp*.
      * This is a *staging* area of sorts.
      * When creating the backup files themselves, place them into this directory first.  That way they won't be copied accidentally by the *tpfbackup.sh* script!  Once the backup process is complete, then move the file to *upload_ready*.
    * ⛔⚠ **_IMPORTANT NOTE:_** Ensure to set the file ownership on any backup files you create in *upload_ready* as *tpfbackup:tpfbackup*!  Otherwise the script may not be able to see, copy, and/or remove the files!
      * `chown -R tpfbackup:tpfbackup /home/tpfbackup/upload_ready/*` 

[Return to TOC](#toc)


<a name="tpfbackups_primary_backup"/></a>
#### Primary backup

Now that we have an automated process in place to get the backup files on *tpf-primary* to *tpf-admin*, we can create a method to backup your project on *tpf-primary*.

Your projects needs may differ.  For our purposes we're going to assume that your project resides in a subdirectory in */var/www/*.  The same procedure would suffice unchanged if your project resides in */var/www/html/* as well.

* On *tpf-primary* as the *root* user:
  * Create a directory named */home/backup* and give it the appropriate permissions:

    ```sh
    mkdir /home/backup
    chown root:root /home/backup
    chmod 700 /home/backup
    ```

  * Create a file named */home/backup/backup.sh* and add the following contents:

    ```sh
    #!/bin/bash
    
    # Init vars.
    bkupdir='/home/tpfbackup/upload_temp/'
    bkupfile="$bkupdir"'tpfprimarybackup_'`date +%Y%m%d%H%M%S`'.tar.gz'
    
    # Create the backup file.
    # ADD ANY OTHER FILES/DIRECTORIES YOU WISH TO BACKUP TO THE END OF THE FOLLOWING COMMAND!!!
    tar -czvf $bkupfile /var/www
    
    # Move the backup file from the upload_temp to upload_ready directory.
    mv /home/tpfbackup/upload_temp/* /home/tpfbackup/upload_ready/
    # Fix the permissions on the tpfbackup files.
    chown -R tpfbackup:tpfbackup /home/tpfbackup/upload_ready/*
    ```

  * Make the file executable
    * `chmod 700 /home/backup/backup.sh`

  * Make sure this script runs every morning.
    * Add the following to */etc/crontab*:

      ```
      00 01 *  *  * root /home/backup/backup.sh
      ```

    * Now restart crond

      ```sh
      systemctl restart crond
      ```


We should now have a script which runs once daily.  That script will make a backup of all the files and subdirectories in the */var/www* directory.  Then, at 55 minutes past the hour, that backup file should be automatically moved to the *tpf-admin* VM in the */home/backup-primary/uploads* directory.

[Return to TOC](#toc)


<a name="tpfbackups_cidme"/></a>
### Backup *tpf-cidme* 

On *tpf-cidme* we're interested in backing up the */var/www/html/cidme* directory as well as the *Neo4j* graph DB.

[Return to TOC](#toc)


<a name="tpfbackups_cidme_prereq"/></a>
#### *tpf-cidme* prerequisite work

* Create *backup-cidme* user on *tpf-admin*
  * On *tpf-admin*, as the *root* user:

    ```sh
    useradd backup-cidme -g sftponly -s /bin/false
    chown -R root.sftponly /home/backup-cidme/
    chmod g+x /home/backup-cidme/
    mkdir /home/backup-cidme/uploads
    chown backup-cidme.sftponly /home/backup-cidme/uploads/
    ```

* Create *tpfbackup* user on *tpf-cidme*
  * On *tpf-cidme*, as the *root* user:

    ```sh
    useradd tpfbackup
    ```

* Install the *fwknop* software:
  * `yum -y install fwknop`
* Now we need to create a *fwknop* key to enable *tpf-cidme* to access *tpf-admin*.
  * We want to do this as the new *tpfbackup* user, so let's become that user:
    * `su tpfbackup`
  * Execute this commands:
    * Don't forget to replace the values for **TPF-CIDMEVM-IP** below!
      * `fwknop -A tcp/22 -a TPF-CIDMEVM-IP -D admin --key-gen --use-hmac --save-rc-stanza`
  * The keys are saved in */home/tpfbackup/.fwknoprc* in the `KEY_BASE64` and `HMAC_KEY_BASE64` lines.
  * These lines now need to be copied and added to the file */etc/fwknop/access.conf* on *tpf-admin*.
    * This procedure is covered in a previous section.  If you do not recall how to do this, please see the appropriate section above.
    * Don't forget to restart the *fwknopd* service afterwards!
* Set up SSH keys for password-less login from *tpfbackup* user on *tpf-cidme* to *backup-cidme* user on *tpf-admin*.
  * First generate key on *tpf-cidme*, still as the *tpfbackup* user.
    * `mkdir ~/.ssh;chmod 700 ~/.ssh;ssh-keygen -t rsa -f ~/.ssh/id_rsa -P ""`
  * Unfortunately we can not use the *ssh-copy-id* program to copy our key to *tpf-admin*.  We set up the *backup-cidme* user on *tpf-admin* to use *sftp* only, and severely restricted what this user can do.
    * However, we can manually copy the key.
      * Still on *tpf-cidme*, edit the file *~/.ssh/id_rsa.pub*, and copy it's contents.
      * Next log into *tpf-admin* as the *root* user.
        * This procedure has been covered in previous sections above.  You can use the *fwknop* knock and log in as the *tpf* user, then *su* to become *root*, or you can use whatever other method you prefer.
      * Issue these commands:

        ```sh
        mkdir /home/backup-cidme/.ssh
        touch /home/backup-cidme/.ssh/authorized_keys
        chown -R backup-cidme.sftponly /home/backup-cidme/.ssh
        ```

      * Edit the file */home/backup-cidme/.ssh/authorized_keys* and paste the contents of the *id_rsa* file we just copied from *tpf-cidme*.

    * Before we can continue we must make sure this VM has the *tpf-admin* VMs SSH key fingerprint, otherwise the next step will not work.  To do so we're going to attempt to SSH to *tpf-admin*, but we're not going to complete the process.  Simply run the commands below, then, when it asks *Are you sure you want to continue connecting*, type in `yes` and press `ENTER`.

        ```sh
        cd
        fwknop -n admin        
        ssh tpf@admin
        ```

    * We should now be able to *sftp* (**NOT SSH *NOR* SCP!**)without a password from the *tpfbackup* user on *tpf-cidme* to *tpf-admin* as the *backup-cidme* user.
      * On *tpf-cidme* as the *tpfbackup* user:

        ```sh
        fwknop -n admin
        sftp backup-cidme@admin
        ```

      * Another test:

        ```sh
        date > test
        fwknop -n admin
        echo "mput test" | sftp backup-cidme@admin
        ```

        * After running this test, the file *test* should now be on *tpf-admin* in the */home/backup-cidme/uploads* directory.


* **NOTES:** 
  * As mentioned above, you can not use *SSH* nor *SCP* for the *backup-cidme* user on *tpf-admin*.  
    * You may only use *SFTP*!
  * You must use *fwknop* to send a *knock* to *tpf-admin* before attempting to *sftp*.
  * *SFTP* on *tpf-admin* has been restricted to the users *uploads* subdirectory.
    * The user is automatically placed in this directory upon login (*/home/backup-cidme/uploads*)

* Next let's create an automated method of transferring files from *tpf-cidme* to *tpf-admin*.
  * On *tpf-cidme* as the *tpfbackup* user:

    ```sh
    cd
    mkdir upload_ready upload_temp
    chmod 700 upload_ready upload_temp
    ```

 * Create a new new script named */home/tpfbackup/tpfbackup.sh* and add the following contents to it:

    ```
    #!/bin/bash
    
    tpfbkdir="/home/tpfbackup/upload_ready"
    
    if test -d $tpfbkdir
    then
        cd $tpfbkdir
    
        fl=`ls -c1d * 2>/dev/null`
        for fn in $fl
        do
            # Echo date for logging purposes.
            date
    
            # FILES
            if test -f $fn
            then
                # Send a "knock", then wait a couple of seconds to ensure it worked.
                fwknop -n admin
                sleep 5
    
                echo "mput ""$fn" | sftp backup-cidme@admin
                if test $? -eq 0
                then
                    \rm -f "$tpfbkdir""/""$fn"
                fi
            fi
    
            # DIRECTORIES
            # Due to strange sftp issue, directories can not be recursively
            # transferred unless the directory already exists on the other
            # end!  But subdirectories will copy OK... weird.
            if test -d $fn
            then
                # Send a "knock", then wait a couple of seconds to ensure it worked.
                fwknop -n admin
                sleep 5
    
                echo "mkdir ""$fn" | sftp backup-cidme@admin
                echo "mput -r ""$fn" | sftp backup-cidme@admin
                if test $? -eq 0
                then
                    \rm -rf "$tpfbkdir""/""$fn""/"
                fi
            fi
        done
    fi
    ```

  * Make the file executable
    * `chmod 700 /home/tpfbackup/tpfbackup.sh`
  * We want to automate it so this script runs every hour via *cron*.
    * `crontab -e`
    * This will open a text editor.
    * Add this line:
    
      ```
      55 * * * * /home/tpfbackup/tpfbackup.sh 1>>/home/tpfbackup/tpfbackup.log 2>>/home/tpfbackup/tpfbackup.log
      ```
    * Save the file.

[Return to TOC](#toc)


<a name="tpfbackups_cidme_backup"/></a>
#### CIDME backup

Now that we have an automated process in place to get the backup files on *tpf-cidme* to *tpf-admin*, we can create a method to backup your project on *tpf-cidme*.

Your projects needs may differ.  For our purposes we're going to assume that your project resides in a subdirectory in */var/www/*.  The same procedure would suffice unchanged if your project resides in */var/www/html/* as well.

* On *tpf-cidme* as the *root* user:
  * Create a directory named */home/backup* and give it the appropriate permissions:

    ```sh
    mkdir /home/backup
    chown root:root /home/backup
    chmod 700 /home/backup
    ```

  * Create a file named */home/backup/cidmebackup.sh* and add the following contents:

    ```sh
    #!/bin/bash
    
    # Init vars.
    bkupdir='/home/tpfbackup/upload_temp/'
    bkupfile="$bkupdir"'tpfcidmebackup_'`date +%Y%m%d%H%M%S`'.tar.gz'
    neobkupfile="$bkupdir"'tpfcidmebackup_neo4j_'`date +%Y%m%d%H%M%S`

    # Create the backup file.
    # ADD ANY OTHER FILES/DIRECTORIES YOU WISH TO BACKUP TO THE END OF THE FOLLOWING COMMAND!!!
    tar -czvf $bkupfile /var/www/html/cidme
    
    # Back up Neo4j.  This can not be done while it is running so we must shut it down temporarily to do so.
    systemctl stop neo4j
    sleep 5
    neo4j-admin dump --to="$neobkupfile"
    systemctl start neo4j
    gzip "$neobkupfile"
    \rm -f "$neobkupfile"

    # Move the backup file from the upload_temp to upload_ready directory.
    mv /home/tpfbackup/upload_temp/* /home/tpfbackup/upload_ready/
    # Fix the permissions on the tpfbackup files.
    chown -R tpfbackup:tpfbackup /home/tpfbackup/upload_ready/*
    ```

  * Make the file executable
    * `chmod 700 /home/backup/cidmebackup.sh`

  * Make sure this script runs every morning.
    * Add the following to */etc/crontab*:

      ```
      00 01 *  *  * root /home/backup/cidmebackup.sh
      ```

    * Now restart crond

      ```sh
      systemctl restart crond
      ```

We should now have a script which runs once daily.  That script will make a backup of all the files and subdirectories in the */var/www* directory as well as the Neo4j graph DB.  Then, at 55 minutes past the hour, that backup file should be automatically moved to the *tpf-admin* VM in the */home/backup-cidme/uploads* directory.

[Return to TOC](#toc)


<a name="tpfbackups_db"/></a>
### Backup *tpf-db* 

On *tpf-db* we're interested in backing up the *Neo4j* and *MySQL* databases.

[Return to TOC](#toc)


<a name="tpfbackups_db_prereq"/></a>
#### *tpf-db* prerequisite work

* Create *backup-db* user on *tpf-admin*
  * On *tpf-admin*, as the *root* user:

    ```sh
    useradd backup-db -g sftponly -s /bin/false
    chown -R root.sftponly /home/backup-db/
    chmod g+x /home/backup-db/
    mkdir /home/backup-db/uploads
    chown backup-db.sftponly /home/backup-db/uploads/
    ```

* Create *tpfbackup* user on *tpf-db*
  * On *tpf-db*, as the *root* user:

    ```sh
    useradd tpfbackup
    ```

* Install the *fwknop* software:
  * `yum -y install fwknop`
* Now we need to create a *fwknop* key to enable *tpf-db* to access *tpf-admin*.
  * We want to do this as the new *tpfbackup* user, so let's become that user:
    * `su tpfbackup`
  * Execute this commands:
    * Don't forget to replace the values for **TPF-DBVM-IP** below!
      * `fwknop -A tcp/22 -a TPF-DBVM-IP -D admin --key-gen --use-hmac --save-rc-stanza`
  * The keys are saved in */home/tpfbackup/.fwknoprc* in the `KEY_BASE64` and `HMAC_KEY_BASE64` lines.
  * These lines now need to be copied and added to the file */etc/fwknop/access.conf* on *tpf-admin*.
    * This procedure is covered in a previous section.  If you do not recall how to do this, please see the appropriate section above.
    * Don't forget to restart the *fwknopd* service afterwards!
* Set up SSH keys for password-less login from *tpfbackup* user on *tpf-db* to *backup-db* user on *tpf-admin*.
  * First generate key on *tpf-db*, still as the *tpfbackup* user.
    * `mkdir ~/.ssh;chmod 700 ~/.ssh;ssh-keygen -t rsa -f ~/.ssh/id_rsa -P ""`
  * Unfortunately we can not use the *ssh-copy-id* program to copy our key to *tpf-admin*.  We set up the *backup-db* user on *tpf-admin* to use *sftp* only, and severely restricted what this user can do.
    * However, we can manually copy the key.
      * Still on *tpf-db*, edit the file *~/.ssh/id_rsa.pub*, and copy it's contents.
      * Next log into *tpf-admin* as the *root* user.
        * This procedure has been covered in previous sections above.  You can use the *fwknop* knock and log in as the *tpf* user, then *su* to become *root*, or you can use whatever other method you prefer.
      * Issue these commands:

        ```sh
        mkdir /home/backup-db/.ssh
        touch /home/backup-db/.ssh/authorized_keys
        chown -R backup-db.sftponly /home/backup-db/.ssh
        ```

      * Edit the file */home/backup-db/.ssh/authorized_keys* and paste the contents of the *id_rsa* file we just copied from *tpf-db*.
    * Before we can continue we must make sure this VM has the *tpf-admin* VMs SSH key fingerprint, otherwise the next step will not work.  To do so we're going to attempt to SSH to *tpf-admin*, but we're not going to complete the process.  Simply run the commands below, then, when it asks *Are you sure you want to continue connecting*, type in `yes` and press `ENTER`.

        ```sh
        cd
        fwknop -n admin        
        ssh tpf@admin
        ```

    * We should now be able to *sftp* (**NOT SSH *NOR* SCP!**)without a password from the *tpfbackup* user on *tpf-db* to *tpf-admin* as the *backup-db* user.
      * On *tpf-db* as the *tpfbackup* user:

        ```sh
        fwknop -n admin
        sftp backup-db@admin
        ```

      * Another test:

        ```sh
        date > test
        fwknop -n admin
        echo "mput test" | sftp backup-db@admin
        ```

        * After running this test, the file *test* should now be on *tpf-admin* in the */home/backup-db/uploads* directory.


* **NOTES:** 
  * As mentioned above, you can not use *SSH* nor *SCP* for the *backup-db* user on *tpf-admin*.  
    * You may only use *SFTP*!
  * You must use *fwknop* to send a *knock* to *tpf-admin* before attempting to *sftp*.
  * *SFTP* on *tpf-admin* has been restricted to the users *uploads* subdirectory.
    * The user is automatically placed in this directory upon login (*/home/backup-cidme/uploads*)

* Next let's create an automated method of transferring files from *tpf-db* to *tpf-admin*.
  * On *tpf-db* as the *tpfbackup* user:

    ```sh
    cd
    mkdir upload_ready upload_temp
    chmod 700 upload_ready upload_temp
    ```

 * Create a new new script named */home/tpfbackup/tpfbackup.sh* and add the following contents to it:

    ```
    #!/bin/bash
    
    tpfbkdir="/home/tpfbackup/upload_ready"
    
    if test -d $tpfbkdir
    then
        cd $tpfbkdir
    
        fl=`ls -c1d * 2>/dev/null`
        for fn in $fl
        do
            # Echo date for logging purposes.
            date
    
            # FILES
            if test -f $fn
            then
                # Send a "knock", then wait a couple of seconds to ensure it worked.
                fwknop -n admin
                sleep 5
    
                echo "mput ""$fn" | sftp backup-db@admin
                if test $? -eq 0
                then
                    \rm -f "$tpfbkdir""/""$fn"
                fi
            fi
    
            # DIRECTORIES
            # Due to strange sftp issue, directories can not be recursively
            # transferred unless the directory already exists on the other
            # end!  But subdirectories will copy OK... weird.
            if test -d $fn
            then
                # Send a "knock", then wait a couple of seconds to ensure it worked.
                fwknop -n admin
                sleep 5
    
                echo "mkdir ""$fn" | sftp backup-db@admin
                echo "mput -r ""$fn" | sftp backup-db@admin
                if test $? -eq 0
                then
                    \rm -rf "$tpfbkdir""/""$fn""/"
                fi
            fi
        done
    fi
    ```

  * Make the file executable
    * `chmod 700 /home/tpfbackup/tpfbackup.sh`
  * We want to automate it so this script runs every hour via *cron*.
    * `crontab -e`
    * This will open a text editor.
    * Add this line:
    
      ```
      55 * * * * /home/tpfbackup/tpfbackup.sh 1>>/home/tpfbackup/tpfbackup.log 2>>/home/tpfbackup/tpfbackup.log
      ```
    * Save the file.

[Return to TOC](#toc)


<a name="tpfbackups_db_backup"/></a>
#### DB backup

Now that we have an automated process in place to get the backup files on *tpf-db* to *tpf-admin*, we can create a method to backup your project DBs on *tpf-db*.

Your projects needs may differ.  For our purposes we're going to assume that your project resides in a subdirectory in */var/www/*.  The same procedure would suffice unchanged if your project resides in */var/www/html/* as well.

* On *tpf-db* as the *root* user:
  * Create a directory named */home/backup* and give it the appropriate permissions:

    ```sh
    mkdir /home/backup
    chown root:root /home/backup
    chmod 700 /home/backup
    ```

  * Create a file named */home/backup/dbbackup.sh* and add the following contents:
    * ⚠ **_IMPORTANT NOTE!_** In the section below where we're backing up the MySQL databases, *TPF* has not set up any, so this is only relevant if you have any set up!  If you DO have any, they need to be specified where **_MYSQL_DB_NAME_GOES_HERE_** is below (one line per DB dump, **_it can only be done one-at-a-time_**!).
    * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), use the value for the **_TPF-DBVM-BKUPMYSQLPASS_** setting.

    ```sh
    #!/bin/bash
    
    # Init vars.
    bkupdir='/home/tpfbackup/upload_temp/'
    dbbkupfile="$bkupdir"'tpfdbbackup_db_'`date +%Y%m%d%H%M%S`
    neobkupfile="$bkupdir"'tpfdbbackup_neo4j_'`date +%Y%m%d%H%M%S`
   
    # Back up Neo4j.  This can not be done while it is running so we must shut it down temporarily to do so.
    systemctl stop neo4j
    sleep 5
    neo4j-admin dump --to="$neobkupfile"
    systemctl start neo4j
    gzip "$neobkupfile"
    \rm -f "$neobkupfile"

    # Backup the relevant MySQL databases.  
    # IF THERE ARE NONE TO BACK UP THEN THIS SECTION CAN BE SKIPPED!!!
    # IF THERE ARE MORE THAN ONE TO BACK UP THEN THIS NEEDS TO BE RUN MULTIPLE TIMES, ONCE
    # PER DATABASE!  EACH DATABASE NEEDS A DIFFERENT FILE NAME!!!
    #mysqldump -u tpfbackup -pTPF-DBVM-BKUPMYSQLPASS MYSQL_DB_NAME_GOES_HERE > $dbbkupfile
    #gzip $dbbkupfile

    # Move the backup file from the upload_temp to upload_ready directory.
    mv /home/tpfbackup/upload_temp/* /home/tpfbackup/upload_ready/
    # Fix the permissions on the tpfbackup files.
    chown -R tpfbackup:tpfbackup /home/tpfbackup/upload_ready/*
    ```

  * Make the file executable
    * `chmod 700 /home/backup/dbbackup.sh`

  * Make sure this script runs every morning.
    * Add the following to */etc/crontab*:

      ```
      00 01 *  *  * root /home/backup/dbbackup.sh
      ```

    * Now restart crond

      ```sh
      systemctl restart crond
      ```


We should now have a script which runs once daily.  That script will make a backup of all the files and subdirectories in the */var/www* directory.  Then, at 55 minutes past the hour, that backup file should be automatically moved to the *tpf-admin* VM in the */home/backup-db/uploads* directory.

[Return to TOC](#toc)



<a name="tpfbackups_esign"/></a>
### Backup *tpf-esign* 

On *tpf-esign* we're interested in backing up the *SignServer / Wildfly* application, the *Certificate Authority*, the *TPF* web server app, and the *TPF* eSign queue manager.

[Return to TOC](#toc)


<a name="tpfbackups_esign_prereq"/></a>
#### *tpf-esign* prerequisite work

* Create *backup-esign* user on *tpf-admin*
  * On *tpf-admin*, as the *root* user:

    ```sh
    useradd backup-esign -g sftponly -s /bin/false
    chown -R root.sftponly /home/backup-esign/
    chmod g+x /home/backup-esign/
    mkdir /home/backup-esign/uploads
    chown backup-esign.sftponly /home/backup-esign/uploads/
    ```

* Create *tpfbackup* user on *tpf-esign*
  * On *tpf-esign*, as the *root* user:

    ```sh
    useradd tpfbackup
    ```

* Install the *fwknop* software:
  * `yum -y install fwknop`
* Now we need to create a *fwknop* key to enable *tpf-esign* to access *tpf-admin*.
  * We want to do this as the new *tpfbackup* user, so let's become that user:
    * `su tpfbackup`
  * Execute this commands:
    * Don't forget to replace the values for **TPF-ESIGNVM-IP** below!
      * `fwknop -A tcp/22 -a TPF-ESIGNVM-IP -D admin --key-gen --use-hmac --save-rc-stanza`
  * The keys are saved in */home/tpfbackup/.fwknoprc* in the `KEY_BASE64` and `HMAC_KEY_BASE64` lines.
  * These lines now need to be copied and added to the file */etc/fwknop/access.conf* on *tpf-admin*.
    * This procedure is covered in a previous section.  If you do not recall how to do this, please see the appropriate section above.
    * Don't forget to restart the *fwknopd* service afterwards!
* Set up SSH keys for password-less login from *tpfbackup* user on *tpf-esign* to *backup-esign* user on *tpf-admin*.
  * First generate key on *tpf-esign*, still as the *tpfbackup* user.
    * `mkdir ~/.ssh;chmod 700 ~/.ssh;ssh-keygen -t rsa -f ~/.ssh/id_rsa -P ""`
  * Unfortunately we can not use the *ssh-copy-id* program to copy our key to *tpf-admin*.  We set up the *backup-esign* user on *tpf-admin* to use *sftp* only, and severely restricted what this user can do.
    * However, we can manually copy the key.
      * Still on *tpf-esign*, edit the file *~/.ssh/id_rsa.pub*, and copy it's contents.
      * Next log into *tpf-admin* as the *root* user.
        * This procedure has been covered in previous sections above.  You can use the *fwknop* knock and log in as the *tpf* user, then *su* to become *root*, or you can use whatever other method you prefer.
      * Issue these commands:

        ```sh
        mkdir /home/backup-esign/.ssh
        touch /home/backup-esign/.ssh/authorized_keys
        chown -R backup-esign.sftponly /home/backup-esign/.ssh
        ```

      * Edit the file */home/backup-esign/.ssh/authorized_keys* and paste the contents of the *id_rsa* file we just copied from *tpf-esign*.
    * Before we can continue we must make sure this VM has the *tpf-admin* VMs SSH key fingerprint, otherwise the next step will not work.  To do so we're going to attempt to SSH to *tpf-admin*, but we're not going to complete the process.  Simply run the commands below, then, when it asks *Are you sure you want to continue connecting*, type in `yes` and press `ENTER`.

        ```sh
        cd
        fwknop -n admin        
        ssh tpf@admin
        ```

    * We should now be able to *sftp* (**NOT SSH *NOR* SCP!**)without a password from the *tpfbackup* user on *tpf-esign* to *tpf-admin* as the *backup-esign* user.
      * On *tpf-esign* as the *tpfbackup* user:

        ```sh
        fwknop -n admin
        sftp backup-esign@admin
        ```

      * Another test:

        ```sh
        date > test
        fwknop -n admin
        echo "mput test" | sftp backup-esign@admin
        ```

        * After running this test, the file *test* should now be on *tpf-admin* in the */home/backup-esign/uploads* directory.


* **NOTES:** 
  * As mentioned above, you can not use *SSH* nor *SCP* for the *backup-esign* user on *tpf-admin*.  
    * You may only use *SFTP*!
  * You must use *fwknop* to send a *knock* to *tpf-admin* before attempting to *sftp*.
  * *SFTP* on *tpf-admin* has been restricted to the users *uploads* subdirectory.
    * The user is automatically placed in this directory upon login (*/home/backup-cidme/uploads*)

* Next let's create an automated method of transferring files from *tpf-esign* to *tpf-admin*.
  * On *tpf-esign* as the *tpfbackup* user:

    ```sh
    cd
    mkdir upload_ready upload_temp
    chmod 700 upload_ready upload_temp
    ```

 * Create a new new script named */home/tpfbackup/tpfbackup.sh* and add the following contents to it:

    ```
    #!/bin/bash
    
    tpfbkdir="/home/tpfbackup/upload_ready"
    
    if test -d $tpfbkdir
    then
        cd $tpfbkdir
    
        fl=`ls -c1d * 2>/dev/null`
        for fn in $fl
        do
            # Echo date for logging purposes.
            date
    
            # FILES
            if test -f $fn
            then
                # Send a "knock", then wait a couple of seconds to ensure it worked.
                fwknop -n admin
                sleep 5
    
                echo "mput ""$fn" | sftp backup-esign@admin
                if test $? -eq 0
                then
                    \rm -f "$tpfbkdir""/""$fn"
                fi
            fi
    
            # DIRECTORIES
            # Due to strange sftp issue, directories can not be recursively
            # transferred unless the directory already exists on the other
            # end!  But subdirectories will copy OK... weird.
            if test -d $fn
            then
                # Send a "knock", then wait a couple of seconds to ensure it worked.
                fwknop -n admin
                sleep 5
    
                echo "mkdir ""$fn" | sftp backup-esign@admin
                echo "mput -r ""$fn" | sftp backup-esign@admin
                if test $? -eq 0
                then
                    \rm -rf "$tpfbkdir""/""$fn""/"
                fi
            fi
        done
    fi
    ```

  * Make the file executable
    * `chmod 700 /home/tpfbackup/tpfbackup.sh`
  * We want to automate it so this script runs every hour via *cron*.
    * `crontab -e`
    * This will open a text editor.
    * Add this line:
    
      ```
      55 * * * * /home/tpfbackup/tpfbackup.sh 1>>/home/tpfbackup/tpfbackup.log 2>>/home/tpfbackup/tpfbackup.log
      ```
    * Save the file.

[Return to TOC](#toc)


<a name="tpfbackups_esign_backup"/></a>
#### eSign backup

Now that we have an automated process in place to get the backup files on *tpf-esign* to *tpf-admin*, we can create a method to backup your project eSign data on *tpf-esign*.

* On *tpf-esign* as the *root* user:
  * Create a directory named */home/backup* and give it the appropriate permissions:

    ```sh
    mkdir /home/backup
    chown root:root /home/backup
    chmod 700 /home/backup
    ```

  * Create a file named */home/backup/backup.sh* and add the following contents:


    ```sh
    #!/bin/bash

    # Init vars.
    bkupdir='/home/tpfbackup/upload_temp/'

    # Backup the /var/www/tpfesign directory.
    bkupfile="$bkupdir"'tpfesign_wwwbackup_'`date +%Y%m%d%H%M%S`'.tar.gz'
    tar -czvf $bkupfile /var/www/tpfesign

    # Backup the /home/caadmin/ directory.
    bkupfile="$bkupdir"'tpfesign_cabackup_'`date +%Y%m%d%H%M%S`'.tar.gz'
    tar -czvf $bkupfile /home/caadmin
    
    # Backup the /home/backup/ directory.
    bkupfile="$bkupdir"'tpfesign_backup_'`date +%Y%m%d%H%M%S`'.tar.gz'
    tar -czvf $bkupfile /home/backup

    # Backup the /opt/signserver directory.
    bkupfile="$bkupdir"'tpfesign_signserverbackup_'`date +%Y%m%d%H%M%S`'.tar.gz'
    tar -czvf $bkupfile /opt/signserver

    # Backup the keycloak MySQL database
    bkupfile="$bkupdir"'tpfesign_signserverdbbackup_'`date +%Y%m%d%H%M%S`'.sql'
    mysqldump -u tpfbackup -pChuk4ESIGNChuk1n. signserver > $bkupfile
    gzip $bkupfile

    # Move the backup file from the upload_temp to upload_ready directory.
    mv /home/tpfbackup/upload_temp/* /home/tpfbackup/upload_ready/
    # Fix the permissions on the tpfbackup files.
    chown -R tpfbackup:tpfbackup /home/tpfbackup/upload_ready/*
    ```

  * Make the file executable
    * `chmod 700 /home/backup/backup.sh`

  * Make sure this script runs every morning.
    * Add the following to */etc/crontab*:

      ```
      00 01 *  *  * root /home/backup/backup.sh
      ```

    * Now restart crond

      ```sh
      systemctl restart crond
      ```


We should now have a script which runs once daily.  That script will make a backup of all the files and subdirectories in the */var/www* directory.  Then, at 55 minutes past the hour, that backup file should be automatically moved to the *tpf-admin* VM in the */home/backup-esign/uploads* directory.

[Return to TOC](#toc)


<a name="appendix"/></a>
## APPENDIX

This section contains various useful reference information.

[Return to TOC](#toc)


<a name="certimport"/></a>
### Importing SSL/TLS certificates

* Importing a certificate into Mozilla Firefox
 * Windows - via CLI
   * **_IMPORTANT NOTE!_** This must be done via a command prompt **with administrator privileges**!
   * `certutil -addstore -f Root CERT_FILE`
 * Windows - via GUI
   * *Start* -> *certlm.msc* (type this in) - **requires administrator privilages**
     * Find *Trusted Root Certification Authorities* folder -> right-click -> *All Tasks* -> *import* -> *Local Machine* (may already be selected and grayed out) -> *Next* -> *Browse* (choose cert file - may need hit drop-down for *All Files* due to PEM format) -> *Next* -> *Next* -> *Finish* -> *OK*
 * Linux - via CLI
   * `certutil -A -n "CERT_NICKNAME" -t "CT,C,C" -i CERT_FILE -d MOZILLA_PROFILE_DIR`
     * Where:
       * *CERT_NICKNAME* is the certificate nickname.  This can be anything, it's not critical to be accurate, and only shows up when you are looking at the list of certificates within Firefox.  So if importing the *TPF Server CA*, just use *TPF Server CA* or whatever.
       * *CERT_FILE* is the path to the certificate to import - **MUST BE IN PEM FORMAT!**
       * *MOZILLA_PROFILE_DIR* the path to the current users Firefox profile directory.  This is something like 
`~/.mozilla/firefox/dwgjrbx8.default`
  * Linux - via GUI
    * In Firefox (as of V45) - *Edit* -> *Preferences* -> *Advanced* -> *Certificates* -> *View Certificates* -> *Authorities* (tab) -> *Import* (button). 
    * Choose the file, then mark all three checkboxes.
  * Android - view GUI
    * *Settings* -> *Lock screen and security* -> *Other security settings* -> *CREDENTIAL STORAGE* -> *Install from device storage* -> Choose cert file -> *DONE* -> Add certificate name - This can be anything, it's not critical to be accurate, and only shows up when you are looking at the list of certificates within Android.  So if importing the *TPF Server CA*, just use *TPF Server CA* or whatever. -> In *Used for* choose *VPN and apps* -> *OK*
  * Adobe Acrobat PDF Reader
    * *Edit* -> *Preferences* -> *Signatures* (in left-hand *Categories*) -> *Identities & Trusted Certificates* (in right-hand menu) -> *More* -> *Trusted Certificates* (in left-hand menu) -> *Import* -> *Browse* (in top *Contacts* section) -> Choose cert file -> In *Contacts* click on the certificate -> In bottom *Certificates* section click on the certificate -> *Trust* -> Check the *Use this certificate as a trusted root* checkbox. -> *OK* -> *Import* -< *OK*

[Return to TOC](#toc)


<a name="createclientcert"/></a>
### Create a client certificate

A *client* may or may not be an actual person.  Real people can have certificates as well as the program itself.  In our case the program will have a default certificate too.

* For the remainder of this section, replace **CLIENT.FULL.NAME** with the clients actual full name.  For a person this would be their full name (including middle, if applicable).  For the program this would just be the program name.  
  * **_IMPORTANT NOTE!_** Replace spaces in the name with periods!
  * i.e., *William Jefferson Clinton* would become `William.Jefferson.Clinton`.

* Open a terminal into the *tpf-esign* VM.
* Become the *caadmin* user.
* Go to the `/home/caadmin/ca-tpf-esign` directory.

  ```sh
  cd /home/caadmin/ca-tpf-esign
  ```

* Create the new private key for this client then fix it's file permission.

  ```sh
  openssl genrsa -out private/CLIENT.FULL.NAME-Default.key.pem 2048
  chmod 400 private/CLIENT.FULL.NAME-Default.key.pem
  ```

* Create the certificate signing request for this client.
  * Previously we should have added helpful defaults in our eSign CA config file.  
  * If this *TPF* install is for a small company in one location, then *Country*, *State*, and *Locality* (*City*) you might just be able to press `ENTER` and accept the defaults.
    * **_IMPORTANT NOTE_** If this client is based in a different location than the default, please enter in the   location for this specific client!
  * For *Organization* and *Organizational Unit* just press `ENTER` to accept the defaults we added previously.
  * For *Common Name* enter the clients full name - NO PERIODS NEEDED HERE.  Enter the full name as you would expect it to be seen.  For programs, enter the program name.
    * i.e., `William Jefferson Cliniton`
  * For *E-Mail address*, enter the clients e-mail address.  
    * i.e., the e-mail address which belongs to that specific client.

  ```sh
  openssl req -config ca-tpf-esign.conf -key private/CLIENT.FULL.NAME-Default.key.pem -new -sha256 -out csr/CLIENT.FULL.NAME-Default.csr.pem
  ```

* Fix the permission for the CSR file.

  ```sh
  chmod 444 csr/CLIENT.FULL.NAME-Default.csr.pem
  ```

* Have the *TPF* eSign CA sign the CSR, creating the clients public certificate.
  * This will require the password for the *TPF* eSign CA. 
    * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), use the value for the **_TPF-ESIGNVM-TPFESIGNCAKEYPASS_** setting.

  ```sh
  openssl ca -config ca-tpf-esign.conf -extensions usr_cert -notext -in csr/CLIENT.FULL.NAME-Default.csr.pem -out newcerts/CLIENT.FULL.NAME-Default.cert.pem
  ```

* Fix the permission for the public certificate file.

  ```sh
  chmod 444 newcerts/CLIENT.FULL.NAME-Default.cert.pem
  ```

* The key pair for this client is now stored in two files:
  * The private key (*KEEP SAFE!*) is in the private directory
    * i.e.: `private/CLIENT.FULL.NAME-Default.key.pem`
  * The public key (*may be distributed publically*) is in the newcerts directory
    * i.e.: `newcerts/CLIENT.FULL.NAME-Default.cert.pem`

[Return to TOC](#toc)


<a name="addpdfsigner"/></a>
### Add a PDF signer to SignServer

These instructions will explain how to add a new client to SignServer so they can sign PDFs.

* First we must create a new client keypair (private key & public certificate) for this client.  
  * This is already covered in another section of the [appendix](Track2-Install-Details-Part-3#createclientcert).
    * Ensure to stick with the format of *CLIENT.FULL.NAME-Default* - where spaces in the clients full name are replaced with periods *AND* the text *-Default* is appended!
      * i.e.,:  *William.Jefferson.Clinton-Default*
* Add this keypair to the SignServer *cryptotoken*
  * Put the keypair into a format which SignServer can understand/import.
    * Be sure and replace **every single instance** of *CLIENT.FULL.NAME* below!
    * This will ask you for a password for the export.  Use the same password as the cryptotoken.
      * 📝 If you're using the [track2 settings cheat sheet](track2-settings_cheat_sheet), this is the value for the **_TPF-ESIGNVM-CRYPTOTOKENPASS_** setting.

    ```sh
    cd /home/caadmin/ca-tpf-esign
    openssl pkcs12 -export -name CLIENT.FULL.NAME-Default -in newcerts/CLIENT.FULL.NAME-Default.cert.pem -inkey private/CLIENT.FULL.NAME-Default.key.pem > private/CLIENT.FULL.NAME-Default.p12
    ```

  * Import that keypair into our SignServer cryptotoken:
    * Be sure and replace **every single instance** of *CLIENT.FULL.NAME* below!
    * This will ask for the password for the cryptotoken and the export file.  These are both the same password.

    ```sh
    cd /opt/signserver/signserver/conf/keystore
    keytool -importkeystore -srckeystore /home/caadmin/ca-tpf-esign/private/CLIENT.FULL.NAME-Default.p12 -destkeystore tpfKeystore.p12 -srcstoretype pkcs12
    ```

  * Reload the SignServer crypto token so the new keypair is available.

    ```sh
    /opt/signserver/signserver/bin/signserver reload TPFCryptoToken
    ```

* Create a new *SignServer* *worker* used to sign PDFs with the new keypair.
  * Be sure and replace **every single instance** of *CLIENT.FULL.NAME* below!  Including in the file name!
    * **_IMPORTANT NOTE!_** There is one instance in the file below where it must be entered in ALL LOWER CASE!
      * i.e.: william.jefferson.clinton-default
  * Create a new file named `/opt/signserver/signserver/conf/tpfPdf-CLIENT.FULL.NAME-Default.properties` with the following contents:

      ```
      # General properties
      WORKERGENID1.TYPE=PROCESSABLE
      WORKERGENID1.IMPLEMENTATION_CLASS=org.signserver.module.pdfsigner.PDFSigner
      WORKERGENID1.NAME=PDFSigner-CLIENT.FULL.NAME-Default
      WORKERGENID1.AUTHTYPE=NOAUTH
      # Crypto token
      WORKERGENID1.CRYPTOTOKEN=TPFCryptoToken
      # default below references an alias/name in the above crypto token
      #   IMPORTANT NOTE!  THIS MUST BE ALL LOWER-CASE!!!
      WORKERGENID1.DEFAULTKEY=client.full.name-default
      # Signature Properties
      WORKERGENID1.REASON=Officially issued document
      WORKERGENID1.LOCATION=USA
      WORKERGENID1.DIGESTALGORITHM=SHA1
      # Signature Visibility
      WORKERGENID1.ADD_VISIBLE_SIGNATURE = False
      ```

  * Make *SignServer* aware of this new worker and then activate it.
    * Be sure and replace **every single instance** of *CLIENT.FULL.NAME* below!

    ```sh
    /opt/signserver/signserver/bin/signserver setproperties /opt/signserver/signserver/conf/tpfPdf-CLIENT.FULL.NAME-Default.properties
    /opt/signserver/signserver/bin/signserver reload PDFSigner-CLIENT.FULL.NAME-Default
    ```

The PDF signer should now be available in SignServer with a worker name of *PDFSigner-CLIENT.FULL.NAME-Default*.  This can be tested like this:

  ```sh
  /opt/signserver/signserver/bin/signclient signdocument -workername PDFSigner-CLIENT.FULL.NAME-Default -infile /opt/signserver/signserver/res/test/pdf/sample.pdf -outfile /tmp/sample_SIGNED_BY_CLIENT.FULL.NAME.pdf
  ```

[Return to TOC](#toc)