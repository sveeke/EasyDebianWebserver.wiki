# Frequently Asked Questions

### How long does the script take to complete?
The script takes about ten minutes on a single core VM with 2 GB of RAM.

### I installed the script, what now?
Although you now have a fully functional Debian based webserver, you still need to do a few things 
in order to make it more secure.

1. You should make sure that you can log in with your newly created user account and private key. If succesfull, disable password authentication so only key authentication is allowed. You can do this by editing /etc/ssh/sshd_config and changing the following two lines:
    - Delete the pound (#) before '#AuthorizedKeysFile      %h/.ssh/authorized_keys'
    - Change '#PasswordAuthentication yes' to 'PasswordAuthentication no' (delete pound + yes>no)

2. You should reboot your server to enable the hostname, firewall and possibly also kernel updates. You can do this by using the command 'shutdown -r now' or 'reboot'.

### Okay, I did that too. What now?
You can deploy your website! Below are some steps to help you on your way.

1. Delete the stock Apache index.html (```rm /var/www/html/index.html```)
2. Create a folder for your website (```mkdir /var/www/html/website```)
3. Make sure the DNS of your domain(s) is properly setup. For example:  
    A domain.tld server-ip TTL=3600  
    A www.domain.tld server-ip TTL=3600
4. Create an apache configuration file (```nano /etc/apache2/sites-available/website.conf```) with the following content:  
   
   ```<VirtualHost *:80>```  
      ```ServerName www.domain.tld```  
      ```ServerAlias domain.tld```  
      ```ServerAdmin mail@yourdomain.tld```  
      ```DocumentRoot /var/www/html/website```  

      ```ErrorLog ${APACHE_LOG_DIR}/error.log```  
      ```CustomLog ${APACHE_LOG_DIR}/access.log combined```
   ```</VirtualHost>```


5. Add certificates to the website (```certbot --apache```) and choose secure automated setup.
6. Activate both the configurations (```a2ensite /etc/apache2/sites-available/website*```).
7. Restart the webserver (```service apache2 restart```).
8. Install your website in /var/www/html/website.

### Will this script also run on Ubuntu or other Debian based distributions?
Probably, but I have not tested it. Ubuntu for example comes with UFW already installed, but that should not matter much for the script to run properly. Just try it to see if it works :).

### How does the backup work?
Files and databases in the folders /etc/apache2, /etc/ssl, /etc/php5, /var/www/html and /var/lib/mysql are backupped daily and weekly (at 4:00) to the home directory of the user account that is created with the script (/home/[username]/backup). From there you can copy or sync them with rsync, syncthing, (s)ftp, scp etc. to your backupserver or PC.

The default backup retention (how long the backup files are stored) is 14 days for the daily and 180 days for the weekly backups. You can change this and other things in backup-daily.sh and backup-weekly.sh that are located in /home/[username]/backup/script. 

To restore backups use 'tar -xpzf /path/to/backup.tar.gz -C /path/to/place/backup'.
