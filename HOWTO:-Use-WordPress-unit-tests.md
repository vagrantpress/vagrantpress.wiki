WordPress offer an [automated test suite](https://make.wordpress.org/core/handbook/testing/automated-testing/).

The suite **is not intended to test your WordPress install**. It is intended to be used by WordPress core developers but has some other uses.

Tests run against the WordPress install provided with the suite and dump the database after use.

## What you can test

* plugins and themes on a vanilla install
* patches and changes to the core
* new tests
* hosting environment

## How to use the suite in Vagrantpress

    vagrant ssh
    cd /vagrant/tests
    phpunit