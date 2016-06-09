Welcome to the sylius-explore wiki!

# Sylius basics
## Core models 
* namespace `Sylius\Component\Core\Model` 
* path `vendor/sylius/sylius/src/Sylius/Component/Core/Model/`
* fastest way to find in phpstorm is to search for `AddressInterface.php` in project panel

## Core doctrine mapping 
* path `vendor/sylius/sylius/src/Sylius/Bundle/CoreBundle/Resources/config/doctrine/model/*.orm.xml`
* fastest way to find in phpstorm is to search for `Address.orm.xml` in project panel

## Creating new entity Sylius way
* create model in `AppBundle/Entity/`
* create mapping in `Resources/config/doctrine/`
* create templates in `AppBundle/Resources/views/`
* modify `config.yml`
* modify `routing.yml`

