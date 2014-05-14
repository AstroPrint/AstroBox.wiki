### Use Google DNS Server 

Edit your DNS file `sudo vi /etc/dhcp/dhclient.conf` and add content with:

    prepend domain-name-servers 8.8.8.8, 8.8.4.4; 
