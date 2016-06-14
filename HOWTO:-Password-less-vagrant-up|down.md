Open a terminal and type `sudo visudo` then add

    # Allow passwordless startup of Vagrant with vagrant-hostsupdater.
    Cmnd_Alias VAGRANT_HOSTS_ADD = /bin/sh -c echo "*" >> /etc/hosts
    Cmnd_Alias VAGRANT_HOSTS_REMOVE = /usr/bin/env sed -i -e /*/ d /etc/hosts
    %admin ALL=(root) NOPASSWD: VAGRANT_HOSTS_ADD, VAGRANT_HOSTS_REMOVE

if you're on Ubuntu 14 or newer the third line is

    Cmnd_Alias VAGRANT_HOSTS_REMOVE = /bin/sed -i -e /*/ d /etc/hosts

make sure you change `%admin` to your user name or a group you're in.

----
Source: [Official documentation](https://github.com/cogitatio/vagrant-hostsupdater#passwordless-sudo)