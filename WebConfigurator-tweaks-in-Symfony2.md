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
  - Create repositories `WebConfigurator\Step` and `WebConfigurator\Form` and copy in that \Step & \Form sample like and tweak it to fit to your needs :
    - `Sensio\Bundle\DistributionBundle\Configurator\Step\Secretstep.php`
    - `Sensio\Bundle\DistributionBundle\Configurator\Form\SecretstepType.php`
  - Instanciate the new step in a `boot function` in main function `MyBundle.php`
  - Create a new view in `Resources\Configurator\Step`

## Overriding Configurator templates
  - Insert in our WebController for stepAction a line to replace in getTemplate() by our template : 
     - `$renderTemplate = str_replace("SensioDistributionBundle", "TangaraCoreBundle", $step->getTemplate());`