# Requirements

- PHP5+
- Apache2
- Mod_Rewrite (htaccess)
- Existing PokemonGo-Map Mysql database

# Installing Apache2
- $ sudo apt-get update && sudo apt-get upgrade
- $ sudo apt-get install apache2 apache2-doc apache2-utils
- $ sudo a2dismod mpm_event && sudo a2enmod mpm_prefork
- $ sudo a2enmod rewrite
- $ sudo service apache2 restart
- $ sudo nano /etc/apache2/sites-enabled/mysite.conf
- Remove everything and past this, http://pastebin.com/raw/4gCE1nHw ! This will make your file work with the httaccess we provide under http and https, also if you are running MAP on the same server will move the map under yourdomain.xyz/go/.
Also, this config will work with https://letsencrypt.org/! 
- LetsEncrypt.org guide: https://certbot.eff.org/#ubuntutrusty-apache

# Setting up the page
- Rename htaccess to .htaccess
- Edit config.php file. Add your MySQL connexion information and the time delay between your timezone and GMT. (eg: Brussels is + 2 GMT)
- Edit **functions.php** if you want to change the language (Line 13) **NOTE: YOU MUST KEEP "en" : true IN variables.json FILE.**