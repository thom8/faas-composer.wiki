## Problems / Issues

1. Use Composer to build sites without forcing users to learn Composer - https://www.drupal.org/node/2908394

As more modules adopt composer to manage their own dependencies this is forcing users who are used to downloading modules directly from D.O and/or via the update manager to use composer to install the additional module dependencies. There's a few composer UI tools available however they still requires a basic understanding of how composer works.

2. [META] Replace update_manager with a more powerful solution - https://www.drupal.org/node/2912406

Currently the [update manager](https://www.drupal.org/docs/8/core/modules/update/overview) for installing modules via the admin UI is broken for any modules which have composer dependencies. For example if you try to install the [address module](https://www.drupal.org/project/address) the module source is downloaded but the [module dependencies](http://cgit.drupalcode.org/address/tree/composer.json#n8) are not.

3. Implement automatic background updates for highly critical security issues - https://www.drupal.org/node/2367319

Updates should be able to automatically applied especially for highly critical security issues. It would be nice if the solution provided a way to update core and contrib modules not only for security issues.


## Proposed Solution

This project is at a Proof of concept stage but it could be a solution to all these issues.

### FaaS / Serverless

To explain the progress to this point it's important to understand the concept of FaaS also known a "Serverless". [AWS Lamba](https://aws.amazon.com/lambda) is probably the most well known example. Basically, it's a way to deploy a single function to the cloud, often it will expose an endpoint and allow arguments to be passed in. The cost model for these functions are usually calculated based on the runtime. 

The [serverless framework](https://serverless.com/) extends on this concept and allow a standardise method for creating these functions and deploying them to multiple providers.

The issue with using FaaS on with a cloud provider is you have no control what is in the base container when the function is executed, there have been [shims](https://github.com/araines/serverless-php) created as a working however these often increase the execution time and still usually have a hard timeout limit.

[OpenFaaS](https://www.openfaas.com/) solves these issues as it allows you to build your own execution container as well as control the timeout, it just requires a swarm/kubernetes cluster to deploy the functions to which can almost be run [anywhere](https://kubernetes.io/docs/setup/pick-right-solution/) including cloud providers.

This project creates a set of [FaaS functions](https://github.com/thom8/faas-composer/blob/master/faas-composer.yml#L7-L67) which can be deployed to any cluster set in the [gateway](https://github.com/thom8/faas-composer/blob/master/faas-composer.yml#L3). Once deployed each has their own endpoint which can be invoked externally and will pipe the raw data as Standard input to the container and execute the `fprocess`. The Standard output is then returned to the client making the request. With that in mind composer can be executed remotely by passing the `composer.json` file as input then running a command and returning the output.

Example: `curl -d "$(cat composer.json)" http://localhost:8080/function/composer_update -o composer.lock`



* Changes required for Drupal project

Drupal would need to make modification to the update module to support integration 


* Changes required for Drupal.org