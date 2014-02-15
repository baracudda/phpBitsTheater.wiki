When you install all the files into your "htdocs" folder, you need to do a search and replace on "com\blackmoonit\bits_theater" to "your\domain\myproject".  The file extensions you will need to perform this replace on is *.php and *.tpl.

Apache stuff here

Once you have Apache set up, just visit the site and it will start installation script.  You will want full access rights in the folder so it can install itself.

Configuration files are stored in `app/config/[%server_name]/*` so that you can have a localhost development machine and a server you upload files to all share the same repository and their config files should not collide.