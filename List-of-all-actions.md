The EasyDebianWebserver script actually changes quite a lot (so you won't have to :). Below are all the actions done by the script (chronological order).

### Checking requirements
The script checks whether the script runs as root, whether the Debian version is '8 Jessie' or '9 Stretch' and if there is a working internet connection present.

### User input
The script needs some basic information from the user. It asks for the server's hostname, the backup account's user name and password, the user account's user name, password and public key (optional) and the MySQL root password.

### Change hostname
The script adds the given hostname to `/etc/hostname`.

### Replace repositories
The script replaces `/etc/apt/sources.list` with either [Debian8-sources.list](https://github.com/sveeke/EasyDebianWebserver/blob/Release-1.1/resources/debian8-sources.list) or [Debian9-sources.list](https://github.com/sveeke/EasyDebianWebserver/blob/Release-1.1/resources/debian9-sources.list).

### Update operating system
The package list will be downloaded from the repositories and Debian will be upgraded.

### Install new software
The software will be downloaded and installed. For a complete list, look at [wiki](https://github.com/sveeke/EasyDebianWebserver/wiki/Software).

### Setup backup account
The script will create the backup user with the chosen password, create the backup folders in `/home/[backup-account]/backup/`, add the scripts and README and sets the folder and file permissions correctly.

### Setup user account (optional)
If wanted, the script will create the user account with the chosen password and SSH public key, add the user to `/etc/sudo.d/` and set the folder and file permissions correctly.

The file in `/etc/sudoers.d` looks like this:<br>
`# User privilege specification`<br>
`[username]   ALL=(ALL:ALL) ALL`

### Harden SSH
When chosen to do so, the script will harden the rather bad and insecure default `sshd_config` of Debian. The most important changes are:

* `MaxAuthTries 3` instead of 10
* `MaxSessions 3` instead of 10
* `PermitRootLogin no` instead of yes
* `PasswordAuthentication no` instead of yes
* `PubkeyAuthentication yes` instead of no
* `X11Forwarding no` instead of yes

Debian 8 doesn't seem to come with host keys for ed25519. This is bad because all the other options are NIST/NSA-recommended. The scripts adds the host keys for ed25519 with `ssh-keygen -q -f /etc/ssh/ssh_host_ed25519_key -N "" -t ed25519`

### Configure firewall
UFW will be configured with the following parameters:

* `ufw default deny incoming`
* `ufw limit ssh`
* `ufw allow http`
* `ufw allow https`
* `ufw logging on`

UFW will be active after the first reboot.

### Configure unattended-upgrades
Some Debian versions don't configure unattended-upgrades automatically. The script adds the configuration just to be sure it will work.

### Configure webserver
Quite a lot happens here.

* The apache `ServerTokens` parameter is set to `prod` to minimize the information that is leaked by the webserver.
* The apache `ServerSignature` parameter is set to `off` to minimize the information that is leaked by the webserver.
* The http header `X-XSS-Protection` is set to `1; mode=block`.
* The http header `Content-Security-Policy` is set to `script-src 'self'; object-src 'self'`.
* The http header `X-Frame-Options` is set to `DENY`.
* The http header `X-Content-Type-Options` is set to `nosniff`.
* The http header `Strict-Transport-Security` is set to `max-age=63072000; includeSubdomains; preload`.
* The http header `Refferer-Policy` is set to `same-origin`.
* The http header `X-Permitted-Cross-Domain-Policies` is set to `none`.
* The apache modules rewrite, actions, ssl, headers are actived.
* The apache configuration security.conf is activated.
* The `SSLProtocol` in `/etc/letsencrypt/options-ssl-apache.conf` is changed to `all -SSLv2 -SSLv3 -TLSv1`.
* The `SSLCipherSuite` in `/etc/letsencrypt/options-ssl-apache.conf` won't accept the `3DES` cipher anymore.

### Harden MySQL
This only works on Debian 9. It does the same thing as `mysql_secure_installation` that is being installed automatically. It:

* Sets the password for the MySQL root account.
* Disallows remote root login to MySQL.
* Removes the anonymous users.
* Removes test databases and the access to them.
* Flushes all privileges.

### Configure automatic backup
More information on the automatic backup can be found on the home page of this wiki. In short, a cronjob in `/etc/cron.d/automated-backup` will run the backup script in `/home/[backup-user]/backup/` every day at 4.00. The backups are placed in `/home/[backup-user]/backup/files` and `/home/[backup-user]/backup/databases`.

That's most of it!