## Composer fails during initial `vagrant up`

When running `vagrant up` for the first time, you may get a ton of errors at the end of the installation process. Inspect the verbose output from the installation and look for the following line:

> The following exception is caused by a lack of memory and not having swap configured

> Check [https://getcomposer.org/doc/articles/troubleshooting.md#proc-open-fork-failed-errors] for details

This error indicates that, for whatever reason, Vagrant's VM hasn't been allocated enough memory for Composer to carry out the inital scaffolding process. You can get around this by making the following edit to the default `Vagrantfile`: 

```
config.vm.provider :virtualbox do |vb|
    # Add the following line if Composer is running out of RAM
    vb.memory = 2048
    vb.customize ['modifyvm', :id, '--natdnshostresolver1', 'on']
    vb.customize ['modifyvm', :id, '--natdnsproxy1', 'on']
end
```

(You may wish to try reducing the amount of memory you're allocating Vagrant if your development machine is itself hard up for RAM.)