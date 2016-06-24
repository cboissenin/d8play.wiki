Add Drupal Packagist in composer.json : 

    {
      "repositories": [
        {
          "type": "composer",
          "url": "https://packagist.drupal-composer.org"
        }
      ]
    }


Install a module with composer : 

    composer require drupal/pathauto 8.1.0-alpha3 


1. Add the Drupal Packagist repository

composer config repositories.drupal composer https://packagist.drupal-composer.org
This allows Composer to find Address and the other Drupal modules.

2. Download Address

composer require "drupal/address ~8.1"
This will download the latest release of Address.
Use 8.1.x-dev instead of ~8.1 to get the -dev release instead.
Use composer update drupal/address --with-dependencies to update Address to a new release.

more info : https://www.drupal.org/node/2404989