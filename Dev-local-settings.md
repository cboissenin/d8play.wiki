    /**
     * Enable local development services.
     */
     $settings['container_yamls'][] = DRUPAL_ROOT . '/sites/development.services.yml';



Disable the render cache (this includes the page cache)

    $settings['cache']['bins']['render'] = 'cache.backend.null';

Disable Dynamic Page Cache

    $settings['cache']['bins']['dynamic_page_cache'] = 'cache.backend.null';





Disable CSS and JS aggregation.

    $config['system.performance']['css']['preprocess'] = FALSE;
    $config['system.performance']['js']['preprocess'] = FALSE;



Disable Twig cache at level template (inside development.services.yml)

    parameters:
      twig.config:
        debug: true
        auto_reload: true
        cache: false