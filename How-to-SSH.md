
    >ssh vagrant@vagrantpress.dev
    The authenticity of host 'vagrantpress.dev (192.168.50.4)' can't be established.
    ECDSA key fingerprint is SHA256:rdkZfI4gUQkB6Dx/3scnhITgvgS+wNplYHnLJfEoRL4.
    Are you sure you want to continue connecting (yes/no)? yes
    Warning: Permanently added 'vagrantpress.dev,192.168.50.4' (ECDSA) to the list of known hosts.
    vagrant@vagrantpress.dev's password: vagrant


the logged in screen is as follows

    Welcome to Ubuntu 14.04.5 LTS (GNU/Linux 3.13.0-129-generic x86_64)

     * Documentation:  https://help.ubuntu.com/

      System information as of Fri Nov 17 03:30:14 UTC 2017

      System load:  0.0               Processes:           88
      Usage of /:   4.5% of 39.34GB   Users logged in:     0
      Memory usage: 41%               IP address for eth0: 10.0.2.15
      Swap usage:   0%                IP address for eth1: 192.168.50.4

      Graph this data and manage this system at:
        https://landscape.canonical.com/

      Get cloud support with Ubuntu Advantage Cloud Guest:
        http://www.ubuntu.com/business/services/cloud

    New release '16.04.3 LTS' available.
    Run 'do-release-upgrade' to upgrade to it.


    Last login: Fri Nov 17 03:30:14 2017
    _____________________________________________________________________
    **WARNING!** Your environment specifies an invalid locale.
     This can affect your user experience significantly, including the
     ability to manage packages. You may install the locales by running:

       sudo apt-get install language-pack-UTF-8
         or
       sudo locale-gen UTF-8

    To see all available language packs, run:
       apt-cache search "^language-pack-[a-z][a-z]$"
    To disable this message for all users, run:
       sudo touch /var/lib/cloud/instance/locale-check.skip
    _____________________________________________________________________
    vagrant@vagrantpress:~$

fix the invalid locale error

    vagrant@vagrantpress:~$ locale
    locale: Cannot set LC_CTYPE to default locale: No such file or directory
    locale: Cannot set LC_ALL to default locale: No such file or directory
    LANG=en_US.UTF-8
    LANGUAGE=
    LC_CTYPE=UTF-8
    LC_NUMERIC="en_US.UTF-8"
    LC_TIME="en_US.UTF-8"
    LC_COLLATE="en_US.UTF-8"
    LC_MONETARY="en_US.UTF-8"
    LC_MESSAGES="en_US.UTF-8"
    LC_PAPER="en_US.UTF-8"
    LC_NAME="en_US.UTF-8"
    LC_ADDRESS="en_US.UTF-8"
    LC_TELEPHONE="en_US.UTF-8"
    LC_MEASUREMENT="en_US.UTF-8"
    LC_IDENTIFICATION="en_US.UTF-8"
    LC_ALL=
    vagrant@vagrantpress:~$ export LANGUAGE=en_US.UTF-8; export LANG=en_US.UTF-8; export LC_ALL=en_US.UTF-8; locale-gen en_US.UTF-8
    Generating locales...
      en_US.UTF-8... up-to-date
    Generation complete.
    vagrant@vagrantpress:~$


