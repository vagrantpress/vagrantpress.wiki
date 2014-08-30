WordPress Multisite doesnt like running with a port number in the URL, so the first thing you will need to do is edit the Vagrantpress Vagrantfile and change the port forwarding from *8080* to *80*. Find the line
```
config.vm.network :forwarded_port, guest: 80, host: 8080
```
and change it to
```
config.vm.network :forwarded_port, guest: 80, host: 80
```
Make sure that you have no other web server running on your host box, start things up and get into the ssh shell.
```
vagrant up
vagrant ssh
```
Next, install wp-cli in the Vagrant VM. Files for wordpress are in ```/vagrant/wordpress``` and adding a "--path" to every command is really annoying, so put a small file into the home directory:
```
mkdir .wp-cli
vi .wp-cli/config.yml
```
add the line 
```
path: /vagrant/wordpress 
```
and save the file. Other configuration options for wp-cli can also be defaulted in the ```config.yml``` file.  Take a look at the wp-cli configuration options for details.  Now, you want to download wp-cli and install it:

```
curl -L https://raw.github.com/wp-cli/builds/gh-pages/phar/wp-cli.phar > wp
sudo mv wp /usr/local/bin/wp
sudo chmod +x /usr/local/bin/wp
```
at this point wp-cli should be installed and fully working. Test it by running ```wp --info```.  Since we moved the WordPress from port *8080* to port *80*, we need to update the database:

```
wp search-replace 'localhost:8080' 'localhost'
```
Next, the magic step

```
wp core multisite-convert
```
And create your first site:

```
wp site create --slug=testing
```
The last thing that's missing is the .htaccess rules. Fire up an editor

```
vi /vagrant/wordpress/.htaccess
```
and enter:

```
RewriteEngine On
RewriteBase /
RewriteRule ^index\.php$ - [L]

# add a trailing slash to /wp-admin
RewriteRule ^([_0-9a-zA-Z-]+/)?wp-admin$ $1wp-admin/ [R=301,L]

RewriteCond %{REQUEST_FILENAME} -f [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^ - [L]
RewriteRule ^([_0-9a-zA-Z-]+/)?(wp-(content|admin|includes).*) $2 [L]
RewriteRule ^([_0-9a-zA-Z-]+/)?(.*\.php)$ $2 [L]
RewriteRule . index.php [L]
```
Step over into /etc/apache2/sites-enabled/ and edit the site configuration:

```
sudo vi 000-default
```
Find the line saying ```AllowOverride None``` and change the value to be ```AllowOverride All``` and delete the rewrite rules so that the directory config for ```/vagrant/wordpress``` looks like:

```
        <Directory /vagrant/wordpress>
            Options Indexes FollowSymLinks
            AllowOverride All
            RewriteEngine On
        </Directory>
```
save the file, and bounce apache:

```
sudo apachectl restart
```

At this point everything should be up and running - point a browser at ```http://localhost/wp-admin/network/```, and log in, and you should see a fully working multisite WordPress with 2 sites.

**If you get a 403 Forbidden error**

In Apache 2.4.7, you may get a "403 Forbidden You don’t have permission to access / on this server" when you try to go to localhost. If that is the case, then you will have to change your apache2.conf file.

Go to /etc/apache2 and edit the apache2.conf file

```
sudo vi apache2.conf
```

Find this section:

```
<Directory />
     Options FollowSymLinks
     AllowOverride None
     Require all denied
</Directory>
```

And change the line "Require all denied" to "Require all granted"

Save and restart Apache

(thanks to [http://nixmash.com/linux/changes-that-will-affect-you-in-apache-2-4-7/](http://nixmash.com/linux/changes-that-will-affect-you-in-apache-2-4-7/) for the hint on changes in Apache 2.4.7) 
