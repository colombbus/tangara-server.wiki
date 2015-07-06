# Installation

##  Get composer

### Linux
  * In main directory `tangara-server`, run the command : 
  * `curl -sS https://getcomposer.org/installer | php`
  * then `php composer.phar install`
  * Prepare informations like DB password, mail of server admin, etc.

### Windows
* WARNING : NO ACCENT IN DIRECTORY PATH
* Set PHP home in Environmental variables
  * Computer > Properties > Systems settings > Environment variables
  * Then add to `PATH` : `C:\wamp\bin\php\php5.x.xx`
* then run :
    * `C:\Users\username>cd C:\bin`
    * `C:\bin>php -r "readfile('https://getcomposer.org/installer');" | php`

  Or it is possible to run [Composer-Setup.exe](https://getcomposer.org/Composer-Setup.exe)
  * but files are installed in `C:\ProgramData\ComposerSetup\bin`
* Add the apache module `php_openssl.dll` : 
  * Find `php.ini` (C:\wamp\bin\php\php5.x.xx) 
  * uncomment `php_openssl.dll` by removing `;`

More informations about `composer.phar` and `vendor` [here](http://symfony.com/fr/doc/current/book/installation.html#installation-updating-vendors)

## Upgrade vendors

### with `composer.phar`
  * Open a console and find the right directory like `cd C:\tangara-server`
  * Then `php composer.phar update`

## Auto install (beta version)
  * run `http://localhost/tangara-server/web/config.php`

## Manual install

### Create a DB 
####with php
  * `php app/console doctrine:database:create`

#### ie PHPmyAdmin
  * Create a DB (ie `tangaradb`)

### Update Doctrine schema
  * `php app/console doctrine:schema:update --force`

### Create super admin
  * `php app/console fos:user:create --super-admin`

### Translations 

  * `php app/console translation:update --force fr TangaraCoreBundle`

### Export assets

  * `php app/console assets:install`

### In Tangara-client 

  * Create `config.json` in `js/tangara/resources/` based on `config.json.dist`

### Wamp tweaks 
  * Remove the `.htaccess` in `tangara-server/web`