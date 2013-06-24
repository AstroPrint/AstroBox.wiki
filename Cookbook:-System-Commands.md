# Cookbook: System Commands

This node's purpose is to collect useful system commands you can add to OctoPrint's [configuration](https://github.com/foosel/OctoPrint/wiki/Configuration) in the `system > actions` section to fulfill certain tasks. Feel free to contribute!

## Shutdown the server (Linux)

Adds a system command to the "System" dropdown that shuts down/powers off the host OctoPrint is running on. Note: You'll first have to add a sudo rule for the system user OctoPrint is running under (for me that's the default user pi):

    pi@raspberrypi ~ $ sudo -s
    root@raspberrypi:/home/pi# cat > /etc/sudoers.d/octoprint-shutdown
    pi ALL=NOPASSWD: /sbin/shutdown
    ^D
    root@raspberrypi:/home/pi# exit

Then add this to the system commands section in `config.yaml`:

    - name: Shutdown
      action: shutdown
      command: sudo shutdown -h now
      confirm: You are about to shutdown the system.

## Reboot the server (Linux)

Adds a system command to the "System" dropdown that reboots the host OctoPrint is running on. If you have OctoPrint set to start automatically on boot up this is a quick way to restart the server e.g. in case of an update. Note: You'll first have to add a sudo rule for the system user OctoPrint is running under (for me that's the default user pi):

    pi@raspberrypi ~ $ sudo -s
    root@raspberrypi:/home/pi# cat > /etc/sudoers.d/octoprint-shutdown
    pi ALL=NOPASSWD: /sbin/shutdown
    ^D
    root@raspberrypi:/home/pi# exit

Then add this to the system commands section in `config.yaml`:

    - name: Shutdown
      action: reboot
      command: sudo shutdown -r now
      confirm: You are about to reboot the system.

## Update OctoPrint (Linux, git)

This adds an "Update" command to the "System" dropdown in OctoPrint for when you have OctoPrint installed from git, always run on the same branch and want to keep that up to date. You will have to restart the server after an update for the changes to take affect, so you'll most probably want to combine this with the reboot command above. The snippet below assumes that your OctoPrint installation resides in ``~/OctoPrint``.

    - name: Update (git pull)
      action: update
      command: cd ~/OctoPrint && git pull
      confirm: You are about to update Octoprint.
