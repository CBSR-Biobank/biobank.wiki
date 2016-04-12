> [[Wiki|Home]] ▸ [[Server Installation|server-installation]]  ▸ **Apache fronting JBoss**

# Apache fronting JBoss

These instructions allow for the Apache Web server to front the Web
Application running under JBoss.

## Installation instructions

1.  *Install Apache*: in Ubuntu execute the following command on the
    command line:

    ```bash
    sudo apt-get update
    sudo apt-get install apache2
    ```

1.  *Install mod_jk*: To install @mod_jk@ in Ubuntu execute the
    following command on the command line:

    ```bash
    sudo apt-get install libapache2-mod-jk
    ```

    This wil also enable the module.

1.  Ensure the following settings are enabled in
    `/etc/apache2/mods-enabled/jk.conf`:

    ```bash
    JkWorkersFile /etc/libapache2-mod-jk/workers.properties
    JkLogFile /var/log/apache2/mod_jk.log
    JkLogLevel info
    JkOptions +RejectUnsafeURI
    JkStripSession On
    ```

1.  *Configure the workers properties file*: Edit
    `/etc/libapache2-mod-jk/workers.properties` and Set `workers.tomcat_home`
    to point to the Biobank Jboss directory.

    ```bash
    workers.tomcat_home=/data/jboss/jboss-4.0.5.GA
    ```

    Set `workers.java_home` to point to your Java JRE.

    ```bash
    workers.java_home=/data/java-6-oracle
    ```

1. *Enable SSL connections on Apache server*:

    ```bash
    sudo a2ensite default-ssl.conf
    ```

    Enable the `ssl` module on Apache:

    ```bash
    a2enmod ssl
    ```

1. *Set server name*: Edit the SSL configuration file:

    ```bash
    ServerName __your_server_name_here__
    ServerAlias __your_alias_here__
    ```

    And add the following line in the `<VirtualHost>` section:

    ```bash
    JkMount /biobank* ajp13_worker
    ```

1. *Optional*: create a self signed certificate. Use
   [[these instructions|apache-self-signed-cert]].

1.  *Restart*: restart the appache server and start the Biobank JBoss
    server:

    ```bash
    sudo service apache2 reload
    /etc/init.d/jboss start
    ```

For more SSL certificate info see
`/usr/share/doc/apache2/README.Debian.gz`.

# SSL Certificate for Apache

Usa a TLS/SSL certificate from
[Let’s Encrypt](https://letsencrypt.org/) for the Apache server.

1. Download the Let's Encrypt client from its official repository.

    ```sh
    sudo git clone https://github.com/letsencrypt/letsencrypt /opt/letsencrypt
    ```

1. Set up the SSL certificate.

    ```sh
    cd /opt/letsencrypt
    ./letsencrypt-auto --apache -d biobank.cbsr.ualberta.ca
    ```

    Replace `biobank.cbsr.ualberta.ca` with your server's full DNS name.

1.  Set up auto renewal

    ```sh
    ./letsencrypt-auto renew
    ```

    Now edit the crontab file:

    ```sh
    sudo crontab -e
    ```

    Add the following line to the end of the file:

    ```
    30 2 * * 1 /opt/letsencrypt/letsencrypt-auto renew >> /var/log/le-renew.log
    ```

    This will run a cron job every Monday at 2:30 AM and renew the
    certificate if it has expired. A log of the command's excution is
    saved to `/var/log/le-renew.log`.

If you cannot log in with the client and get the error

```
java.lang.RuntimeException: Could not generate DH keypair and
java.security.InvalidAlgorithmParameterException: Prime size must be
multiple of 64, and can only range from 512 to 1024 (inclusive)
/var/log/le-renew.log
```

Add the following to the end of the first certificate file you have
configured using the SSLCertificateFile directive in
`/etc/apache2/sites-enabled/default-ssl.conf`.

```
-----BEGIN DH PARAMETERS-----
MIGHAoGBAP//////////yQ/aoiFowjTExmKLgNwc0SkCTgiKZ8x0Agu+pjsTmyJR
Sgh5jjQE3e+VGbPNOkMbMCsKbfJfFDdP4TVtbVHCReSFtXZiXn7G9ExC6aY37WsL
/1y29Aa37e44a/taiZ+lrp8kEXxLH+ZJKGZR7OZTgf//////////AgEC
-----END DH PARAMETERS-----
```

For the server at `biobank.cbsr.ualberta.ca` this was added to the
file `/etc/letsencrypt/live/biobank.cbsr.ualberta.ca/cert.pem`.
