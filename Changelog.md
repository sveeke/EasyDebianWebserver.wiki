# Version 1.1
## Version 1.1.0-beta.1
TODO:
- List on wiki with all file locations of files linked to this script.
- Explanation of backup mechanisms.
- List on wiki with everything that the scripts does.
- HELP page in user accounts
- Extra scripts for adding users, replacing sshd_config and stuff in backup account 
- Some handy scripts will now also be downloaded to /home/backup-account/EasyDebianWebserver.
- readme in same location
- Example apache2 vhost file
- Apache config script

## Version 1.1.0-alpha.4
*25-12-2016*
* An optional user account can be created within the script.
* Changed file locations
TODO:
- replacement script of sshd_config
- combine databases and files in backupscript (not sure)



## Version 1.1.0-alpha.3
*22-12-2016*
* Made made the EasyDebianWebserver script compatible with both Debian 8 Jessie and Debian 9 Stretch.
* Made the part that checks OS version a lot simpler.
* Add sudo users to sudoers.d folder instead of sudoers file.
* User account changed to backup account without SSH-key (so only local account).
* Adding additional user accounts is optional.
* Add cronjobs to /etc/cron.d instead of crontab.

## Version 1.1.0-alpha.2
*31-10-2016*
* EasyDebianWebserver.sh will not create other scripts out of itself anymore.
* sources.list will be downloaded and placed in /etc/apt/sources.list.
* backup-daily.sh will be downloaded and placed in /home/$USER/backup/scripts. Variables that were changed by the script in version 1.0 are now changed by sed.
* backup-weekly.sh will be downloadef and placed in /home/$USER/backup/scripts. Variables that were changed by the script in version 1.0 are now changed by sed.
* Simplified the script that checks if Debian 8 Jessie runs and made it compatible with other Linux distro's like CentOS.

## Version 1.1.0-alpha.1 
*25-10-2016*
* All scripts and files were structured better and the lay-out was made more readable.

# Version 1.0
*29-06-2016*
