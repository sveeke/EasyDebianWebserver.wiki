The following software will be installed by the script. Please note that some software is optional, these preferences can be changed in the `USER VARIABLES` section in the top of the script.

# Debian 9 Stretch
Only `stretch main` is being used in `/etc/apt/sources.list`.
* apt-transport-https
* unattended-upgrades
* ntp
* sudo
* zip/unzip
* sysstat
* curl
* dnsutils
* inetutils-traceroute
* apache2
* python-certbot-apache
* php7.0 (optional)
* php7.0-mysql (optional)
* php7.0-gd (optional)
* php7.0-curl (optional)
* libapache2-mod-php7.0 (optional)
* mariadb-client (optional
* mariadb-server (optional)

# Debian 8 Jessie
Only `jessie main` is being used in `/etc/apt/sources.list`. Also, jessie-backports is active because of certbot.
* apt-transport-https
* unattended-upgrades
* ntp
* sudo
* zip/unzip
* sysstat
* curl
* dnsutils
* inetutils-traceroute
* apache2
* python-certbot-apache
* php5.0 (optional)
* php5.0-mysql (optional)
* php5.0-gd (optional)
* php5.0-curl (optional)
* libapache2-mod-php5 (optional)
* mariadb-client (optional
* mariadb-server (optional)