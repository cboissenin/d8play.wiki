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