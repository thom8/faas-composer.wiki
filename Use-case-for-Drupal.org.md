## Problem

Currently the [update manager](https://www.drupal.org/docs/8/core/modules/update/overview) for installing modules via the admin UI is broken for any modules which have composer dependencies. For example if you try to install the [address module](https://www.drupal.org/project/address) the module source is downloaded but the [module dependencies](http://cgit.drupalcode.org/address/tree/composer.json#n8) are not.




## Proposed Solution
* Changes required for Drupal project
* Changes required for Drupal.org