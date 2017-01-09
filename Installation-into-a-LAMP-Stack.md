## Apache Setup
In order for the website to operate correctly, Apache needs to have a couple of configurations enabled before trying the website installation. First and foremost is the need to enable mod_rewrite.  Depending on the Apache version you are running, this can be accomplished by either editing the `/etc/apache2/apache.conf` configuration file (older versions) or by sym-linking `/etc/apache2/mods-enabled/rewrite.load` to `../mods-available/rewrite.load` (the more modern way). 

The next configuration can happen in one of two forms:
  * Enable .htaccess overrides.  This is a great "EZ mode" choice to get a site up and running, but is usually shunned by admins that want more efficiency for "live sites". Turning this option on means editing the /etc/apache2/sites-enabled/000-default config file and changing the section for <Directory /var/www/> to "AllowOverride all" instead of "AllowOverride none". Once the file has been edited, you will need to restart Apache.

  -- OR -- 

  * Copy/edit the example.apache2.conf out of the website's /configs folder into Apache's /etc/apache2/sites-enabled folder.  Once you have that copied, you will need to edit the first line in that file so that <Directory /var/www/mysite/> it the actual path you used when uploading the website files – which in our example is /var/www/pulse.  Once the file has been copied and edited, you will need to restart Apache.

Common error logs to check while developing is the Apache error log typically found at `/var/log/apache2/error.log` and the the normal system log typically found at `/var/log/syslog`. An example of how to use the tail command to watch these logs update in real-time would be:
> sudo tail -f /var/log/apache2/error.log


## Upload Website Files to the Web Server
Several alternate methods may apply, but the goal is to place the website files as a subfolder inside your server’s webroot folder. Many installations are accomplished as a virtual host, so that is what these instructions lean towards. Your particular installation may vary.
> Ensure you have local access to the server, or at the very least, SSH server access so that you can execute commands such as “mkdir”, “chown”, and “chmod” as part of the installation process. Ensure you have a means to upload files to the server as well.

### Uploading the Files
Connect via the SSH protocol to your server. This can be done via Terminal in Mac OS X, or the PuTTY Client for Windows. Use your access credentials as supplied by your server’s administrator. A typical location to place your website files would be `/var/www/[your website]`. Please refer to your Apache configuration files for the exact location on your server. For example, in standing up an “acme” website, create the appropriately named directory `/var/www/acme` by typing (assuming you have sudo rights):  
> sudo mkdir /var/www/acme  

Ensure this new directory has the same rights group as Apache expects, this group is usually named `apache`, but, again, check with your Apache configuration to be certain. This is important to ensure you have correct permissions to upload your website files into this directory. For example, you can change group ownership by typing:  
> sudo chgrp apache /var/www/acme  

You can now upload the contents of the “acme” website into the directory you created earlier. The `scp` command can be used or a client with a GUI such as Cyberduck for Mac OS X or WinSCP for Windows.

Once all the files are uploaded, repeat the `chgrp` command, but this time with `-R` so that all of the uploaded files will belong to the proper group.
> sudo chgrp apache /var/www/acme

Temporarily change access rights to 777 so that the install script can create the files and directories it needs in order to operate correctly. Once the install script is finished, you will be prompted to return the access rights to their proper configuration. At that time, you may set them back to what your sysadmin requires (755, for example).
> sudo chmod -R 777 /var/www/acme

Media files uploaded to the website will need to reside somewhere outside of the web root to protect them from public access. The website is configurable as to where, but for the purposes of this document, we will assume `/var/mmr/acme`. Create that folder and change its access rights such that Apache is allowed to write to that folder. You may need to modify SELinux, if it is enabled for your server, to allow Apache to write to that particular folder. Change the context to `httpd_sys_content_rw_t`. For example:  
> sudo chcon -R -t httpd_sys_content_rw_t /var/mmr/acme 
 
Chances are that if you need to perform the above command, you may also need to do the same for the install configuration files. Assuming the website is located at /var/www/acme, the following command would allow Apache write access to the install configuration files that need to be written:  
> sudo chcon -R -t httpd_sys_content_rw_t /var/www/acme/configs  

At this point, you should have all the files and access rights needed to run the installation script for the website. However, before proceeding to the installation script, we need to have a database or two (or however many your website needs to connect to) and their credentials on hand in order to complete the installation.

Website configuration files are stored in `configs/[%server_name]/*` so that you can have a localhost development machine and a server you upload files to which all share the same repository and their config files should not collide.

## Database Setup
The web application is able to reside in a single database or it can be split up into several different databases where the website operations related database (users, permissions and the like) are stored separately from the rest of the data. This can be different databases on the same server or even different servers, depending on your needs. This document will describe setting up a single database to house all the data.

### MySQL Database Administration
Using your MySQL database administration application (command line, phpMyAdmin, etc.), create a database and assign it a database-specific user with all rights, except Grant. Make note of the access credentials for the user as you will need them during website installation. An example database and local user will be demonstrated by the next section.  Please be aware that you should be setting up your database server to use UTC timezone. If you are running MySQL 5.7 and have a timezone less than UTC, you will get an error complaining about `1970-01-01 00:01` is an invalid default timestamp.

### Creating a Website Database and User in phpMyAdmin
In the phpMyAdmin web application, you will first want to create a localhost-only user account that will have all but GRANT rights for the database you will be setting up.
1. Log into your phpMyAdmin account.
1. Click the “Privileges” tab at the top of the page.
1. Click “Add a new User” at the bottom of the page.
1. Choose “Local” for “Host”. This populates “localhost” into the text field at right.
1. Choose or generate a password for this new user. Remember this password.
1. For the next section “Database for user”, choose the “Create database with same name and grant all privileges” option.
1. Leave all options unchecked for the following “Global Privileges” and “Resource Limits” sections.
1. Click “Create User”. In the example given above, the new user and database with the same name have been created in phpMyAdmin.
1. At this point, you are ready to run the website installation script.

## Website Installation
Once you have performed the previous steps, you should now be able to navigate to your website and begin the installation script. In the examples used above to stand up an instance of the “acme” website, you would navigate to your webserver’s domain followed by `/acme` to access our website and therefore start the installation script. e.g. `http://www.example.com/acme`  

If everything was set up correctly so far, navigating to your site should yield a prompt asking “Please enter the install passphrase to continue”. The passphrase it expects is located at the root of the website in a file named `install.pw`. The default passphrase is:  
> the quick black wolf jumps over the lazy fox

You may want to view the `install.pw` file to double-check your passphrase. This file is blocked from being served up by Apache, so while your website might be visible to the outside world, this file is not. Once install is complete, feel free to delete `install.pw` as it is no longer necessary, nor used.

### Website Installation Steps
1. The install passphrase can be found in the file “install.pw” in your website’s root directory. Enter it and click “Continue”.
1. You will be prompted to choose the website’s language. Select it and click “Continue”.
1. If your file permissions have been set correctly in previous steps, the website should notify you that your selections have been saved correctly so far. If not, the website will notify you of not being able to save your settings. Please reference the `Uploading the Files` section above to alleviate this.
1. You now need to specify your database connection settings. For our examples that we’ve been using so far, leave everything as its default unless directed to change it.
1. For “Host”, specify “localhost” for both.
1. For “Database Type”, specify “mysql” for both.
1. For “Database Name”, specify the database name you’ve set up in previous steps for both.
1. For Username and Password, specify the Website Database User you created in the phpMyAdmin in previous steps.
1. Leave “Keep config file on failure” as its default (unchecked) and click “Continue”.
1. You should now have both database connections pointing to the same database server (localhost) and the same database name, using the same database login credentials. The only obvious difference is the prefix being used. This allows the database admin to keep all the data in one database, yet easily identify operational data versus website admin related data.
1. Once you finish the installation routine, you will be taken to the registration form to register a website user. This first user is considered the “super admin” which bypasses all permission checks in the system. This user should not be used as a regular account and should only be used for website installation and future upgrades. Email addresses must be unique in the system, but they are not checked for validity, currently. The first user registration will require a registration code, but it will be filled in for you – *do not blank it out*.
1. After creating the “super admin” user, go into the `Admin > Settings` area and double-check that the “Managed Media Root” setting is what it should be; if you used this document as an example, it should be `/var/mmr/acme`.
1. If you plan on using the email functionality of the website; you will need to supply your email information in the “Outgoing Email” section.
1. Click the Save button at the bottom of the page.
1. Referring back to “Upload Website Files to the Web Server”, change the file permissions of the server files back to something that is not wide open. e.g. `chmod –R 775 /var/www/acme`
1. Now would be a good time to set up your website's permission groups and their associate rights.