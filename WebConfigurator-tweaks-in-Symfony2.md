## Configurator
  - Create a WebConfiguratorController in Controller directory
  - Copy the default configurator content from `Sensio\Bundle\DistributionBundle\Controller\ConfiguratorController.php` to `MyBundle\Controller\WebConfigurator.php` in order to tweak it
  - Routing :  
    - In `app/config/routing_dev.yml`, change the routing for `_configurator` to `MyBundle/Resources/config/routing_configurator.yml`
    - Create the file for `MyBundle/Resources/config/routing_configurator.yml` and add routes for 
       - check -> to MyBundle\checkAction()
       - step...
       - final...

## Add step
  - Create a repository `WebConfigurator` in `MyBundle`
  - Create repositories `WebConfigurator\Step` and `WebConfigurator\Form`

## Overriding Configurator templates