# Installation
## Get composer
### Windows
* Set PHP home in Environmental variables
  * Computer > Properties > Systems settings > Environment variables
  * Then add to `PATH` : `C:\wamp\bin\php\php5.x.xx`
* then run 
    * `C:\Users\username>cd C:\bin`
    * `C:\bin>php -r "readfile('https://getcomposer.org/installer');" | php`

  Or it is possible to run [Composer-Setup.exe](https://getcomposer.org/Composer-Setup.exe)
  * but files are installed in `C:\ProgramData\ComposerSetup\bin`
* Add openssl : 
  * Find `php.ini` (C:\wamp\bin\php\php5.x.xx) and locate lines `php_openssl.dll` and remove `;`

## Upgrade vendors
### with `composer.phar`
  * `php composer.phar update`

 more [informations](http://symfony.com/fr/doc/current/book/installation.html#installation-updating-vendors)