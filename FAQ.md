# FAQ (will be moved to wiki)

- How long will installing the script cost
- 
### I installed the script, what now?
You can deploy your website(s)! Below are some steps to help you on your way.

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

5. Add certificates to the website (```certbot --apache```) and choose secure automated setup
6. Activate both the configurations (```a2ensite /etc/apache2/sites-available/website*```)
7. Restart the webserver (```service apache2 restart```)
8. Install your website in /var/www/html/website

### Will this script also run on Ubuntu or other Debian based distributions?
Probably, but I have not tested it. Ubuntu for example comes with UFW already installed but that should not matter much for the script to run properly. Just try it to see if it works :).

### What is backupped to where?
There will be daily local backups of /etc/apache2, etc/ssl, etc/php5, /var/www/html and the MySQL databases to /youruseraccount/backup. From there you can copy or sync them with rsync, syncthing, (s)ftp, scp etc. to your backupserver.