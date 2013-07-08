# Cookbook: System Commands

This node's purpose is to collect useful system commands you can add to OctoPrint's [configuration](https://github.com/foosel/OctoPrint/wiki/Configuration) in the `system > actions` section to fulfill certain tasks. Feel free to contribute!

## Shutdown the server (Linux)

Adds a system command to the "System" dropdown that shuts down/powers off the host OctoPrint is running on. Note: You'll first have to add a sudo rule for the system user OctoPrint is running under (for me that's the default user pi):

    pi@raspberrypi ~ $ sudo -s
    root@raspberrypi:/home/pi# echo "pi ALL=NOPASSWD: /sbin/shutdown" > /etc/sudoers.d/octoprint-shutdown
    root@raspberrypi:/home/pi# exit

Then add this to the system commands section in `config.yaml`:

    - name: Shutdown
      action: shutdown
      command: sudo shutdown -h now
      confirm: You are about to shutdown the system.

## Reboot the server (Linux)

Adds a system command to the "System" dropdown that reboots the host OctoPrint is running on. If you have OctoPrint set to start automatically on boot up this is a quick way to restart the server e.g. in case of an update. Note: You'll first have to add a sudo rule for the system user OctoPrint is running under, see above.

Then add this to the system commands section in `config.yaml`:

    - name: Shutdown
      action: reboot
      command: sudo shutdown -r now
      confirm: You are about to reboot the system.

## Update OctoPrint (Linux, git)

This adds an "Update" command to the "System" dropdown in OctoPrint for when you have OctoPrint installed from git, always run on the same branch and want to keep that up to date. You will have to restart the server after an update for the changes to take affect, so you'll most probably want to combine this with the reboot command above. The snippet below assumes that your OctoPrint installation resides in ``~/OctoPrint``.

    - name: Update (git pull)
      action: update
      command: cd ~/OctoPrint && git pull && sudo pip install -r requirements.txt
      confirm: You are about to update Octoprint.

Note: For the `sudo pip` command to work you'll first have to add a sudo rule for the system user OctoPrint is running under (for me that's the default user pi):

    pi@raspberrypi ~ $ sudo -s
    root@raspberrypi:/home/pi# echo "pi ALL=NOPASSWD: /usr/bin/pip" > /etc/sudoers.d/octoprint-pip
    root@raspberrypi:/home/pi# exit

## Update Raspbian (Linux)

This adds an "Update Raspbian" command to the "System" dropdown in OctoPrint if you want to keep your installation of Rasbian up to date. This command can take some time to complete, so you may get a "Server is offline" error while it is working. You will have to restart the server after an update for the changes to take affect, so you'll most probably want to combine this with the reboot command above. 

    - name: Update Raspbian
      action: update
      command: sudo apt-get -y update && sudo apt-get -y upgrade
      confirm: You are about to update Raspbian.

Note: You'll have to add a sudo rule for the system user OctoPrint is running under (for me that's the default user pi):

    pi@raspberrypi ~ $ sudo -s
    root@raspberrypi:/home/pi# echo "pi ALL=NOPASSWD: /usr/bin/apt-get" > /etc/sudoers.d/octoprint-aptget
    root@raspberrypi:/home/pi# exit