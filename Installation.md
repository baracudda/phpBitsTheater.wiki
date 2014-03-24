When you install all the files into your "htdocs" folder, you need to change `res/templates/Settings::APP_NAMESPACE = 'com_mydomain_mywebapp';` to use your own namespace.  Once that is changed, after the site is installed, your classes will be auto-loaded using that namespace. This way framework files can keep the BITS framework namespace and your own code uses another (better for updating the framework at a later date).

Apache stuff here

Once you have Apache set up, just visit the site and it will start installation script.  You will want full access rights in the folder so it can install itself.

Configuration files are stored in `app/config/[%server_name]/*` so that you can have a localhost development machine and a server you upload files to all share the same repository and their config files should not collide.