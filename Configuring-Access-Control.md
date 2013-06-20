OctoPrint now supports access control.

If access control is enabled, anonymous users (not logged in) will only see the read-only parts of the UI: printer state, available gcode files and stats (upload is disabled), temperature, webcam, gcode viewer, terminal output (sending commands is disabled) and available timelapse movies.

Logged in users will get access to everything besides the Settings and System Commands, which are admin-only.

If access control is disabled, everything is directly accessible.

Enable Access Control
---------------------

Enabling access control via the Settings dialog within OctoPrint is currently not possible. In order to enable it you'll need to manually add

    accessControl:
      enabled: true

to your `config.yaml` and restart the server. OctoPrint will then display a new "Login" button on the right side of the navigation bar.

Creating a new administrator account
------------------------------------

When you enable access control for the first time (no users were yet configured for the OctoPrint instance), OctoPrint provides a default administrator account with both username and password set to `admin`. **It is highly recommended to change this directly after enabling access control!** Either change the password (via the user menu) or create a new admin user.

To do the latter, first login with above credentials, then open the Settings dialog and within that the "Users" tab. Click on "Create new user" and fill in the appearing creation dialog. Make sure to check both the "Active" and "Admin" options and click Confirm. 

Now that you have a new user account, we'll need to delete the default "admin" account. However, in order to prevent any accidents from happening, it is not possible to delete the user that is currently logged in. Therefore close the Settings dialog, log out and log in as your new user. Reopen the "Users" tab in the Settings and delete the default "admin" user.

If you forgot the login credentials, you can reset everything by removing the ~/.octoprint/users.yaml file. rm  ~/.octoprint/users.yaml and then reboot.