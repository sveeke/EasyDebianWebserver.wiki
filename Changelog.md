# Version 1.1
## Version 1.1.0-RELEASE
TODO:
- List on wiki with all file locations of files linked to this script.
- Explanation of backup mechanisms.
- List on wiki with everything that the scripts does.
- HELP page in user accounts
- Extra scripts for adding users (with explanation and stuff), replacing sshd_config and stuff in backup account
- Some handy scripts will now also be downloaded to /home/backup-account/EasyDebianWebserver.
- readme in same location
- Example apache2 vhost file
- Apache config script
- combine databases and files in backupscript (not sure)

## Version 1.1.2-RELEASE
*7-9-2017*
* Added inetutils-traceroute to package list that will be installed.
* Changed default of HARDEN_SSL from 'yes' to 'no' till my sshd_config is better.

## Version 1.1.1-RELEASE
*28-08-2017*
* Fixed missing space.
* Fixed quite restrictive security header.

## Version 1.1.0-RELEASE
*26-08-2017*
* Pushed release-1.1 branch to master.
* Replaced all links in script to new repository.
* Modified all resources to RELEASE.
* 

## Version 1.1.0-BETA.3
*26-08-2017*
* Replaced apt-get with apt.
* Added security.conf based on OWASP best practices.
* Added hardened options-ssl-apache.conf.
* Replaced deprecated httpredir with deb.debian.org in sources.lists.
* Added dnsutils to installed applications.
* Replaced service commands with systemctl commands.
* Fixed bug in backup cronjobs (user was missing).
* Fixed a few typo's and inconsistencies.
* Added automatic replacement of security.conf.
* Added automatic replacement of options-ssl-apache.conf.
* Added optional automatic hardening of SSH.
* PHP and MYSQL are now optional.
* Improved lots of small stuff.

## Version 1.1.0-BETA.2
*22-07-2017*
* Removed most of the 'done' notifiers, since they were useless from a functional perspective.
* Removed some sleeps.
* Changed copyright to 2016-2017.
* Made a huge improvement in the shellcheck tool: moest of the errors/issues are fixed.

## Version 1.1.0-BETA.1
*11-07-2017*
* Replaced the help text in the end of the script with more to the point and usefull information.
* Fixed a couple of bugs that were introduced in 1.1.0-alpha.6.
* Fixed a lot of little things in the language, grammar and consistency.
* Ready for testing in different images of Debian 8 and 9.

## Version 1.1.0-ALPHA.6
*10-07-2017*
* Replaced all tabs with four spaces for consistency and GitHub.
* Replaces all white space with spaces for consistency and GitHub.
* Added unattended hardening of MariaDB/MySQL.
* Removed a lot of redundant/useless chowns, chmods and mkdirs to make the script more efficient.

## Version 1.1.0-ALPHA.5
*18-01-2017*
* Added --no-check-certificate to wgets before software is installed because some Debian (cloud)images don't have the ca-certificates package installed by default. Also ca-certificates is now installed together with the other packages.
* Choosing 'backup' as backup user account name will now give a warning.
* Different backups are now more easily recognizable because of new file names (i.e. backup-sql-(date) instead of backup-(date)).
* Lots of small fixes

## Version 1.1.0-ALPHA.4
*25-12-2016*
* An optional user account can be created within the script.
* Changed file locations

## Version 1.1.0-ALPHA.3
*22-12-2016*
* Made made the EasyDebianWebserver script compatible with both Debian 8 Jessie and Debian 9 Stretch.
* Made the part that checks OS version a lot simpler.
* Add sudo users to sudoers.d folder instead of sudoers file.
* User account changed to backup account without SSH-key (so only local account).
* Adding additional user accounts is optional.
* Add cronjobs to /etc/cron.d instead of crontab.

## Version 1.1.0-ALPHA.2
*31-10-2016*
* EasyDebianWebserver.sh will not create other scripts out of itself anymore.
* sources.list will be downloaded and placed in /etc/apt/sources.list.
* backup-daily.sh will be downloaded and placed in /home/$USER/backup/scripts. Variables that were changed by the script in version 1.0 are now changed by sed.
* backup-weekly.sh will be downloadef and placed in /home/$USER/backup/scripts. Variables that were changed by the script in version 1.0 are now changed by sed.
* Simplified the script that checks if Debian 8 Jessie runs and made it compatible with other Linux distro's like CentOS.

## Version 1.1.0-ALPHA.1 
*25-10-2016*
* All scripts and files were structured better and the lay-out was made more readable.

# Version 1.0
*29-06-2016*
