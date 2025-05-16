To add data to your own grid, you will need to supply a provider. For instance, with the following XML layout, a grid block is created, pointing to a provider `Magento\Catalog\Api\ProductRepositoryInterface`. 

```xml
<?xml version="1.0"?>
<page xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:module:View/Layout:etc/page_configuration.xsd">
    <body>
        <referenceContainer name="content">
            <block
                name="loki_admin_example.grid"
                template="Yireo_LokiAdminComponents::grid.phtml">
                <arguments>
                    <argument name="provider" xsi:type="string">Magento\Catalog\Api\ProductRepositoryInterface</argument>
                </arguments>
            </block>
        </referenceContainer>
    </body>
</page>
```

The provider class in this case is a repository class with a method `getList(SearchCriteria $searchCriteria): SearchResults` and this method is used by LokiAdminComponents to fill the grid. In a similar way, a provider can be a collection, an array-provider or something else.

So how does LokiAdminComponents know which type of provider is used? How does it know how to pull data from the provider? This is where provider handlers come into the game.

# Provider handlers
A provider handler is a class that is registered with the class `Yireo\LokiAdminComponents\ProviderHandler\ProviderHandlerResolver` (via a DI type) and implements the interface `Yireo\LokiAdminComponents\ProviderHandler\ProviderHandlerInterface`.

By default, there are 3 provider handlers:

- `repository` (`Yireo\LokiAdminComponents\ProviderHandler\RepositoryHandler`)
- `collection` (`Yireo\LokiAdminComponents\ProviderHandler\CollectionHandler`)
- `array` (`Yireo\LokiAdminComponents\ProviderHandler\ArrayHandler`)

Each provider handler needs to implement a `match($provider)` method to return `true` and `false`, depending on whether the `$provider` (a repository, collection, array provider) matches.

# Creating a new provider handler
In most cases, the existing providers will be good enough. However, it could be that your data needs to be fetched in a different way. In this case, just create a new class that implements `Yireo\LokiAdminComponents\ProviderHandler\ProviderHandlerInterface` and registers itself with a DI type for `Yireo\LokiAdminComponents\ProviderHandler\ProviderHandlerResolver`:

```xml
<?xml version="1.0"?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:ObjectManager/etc/config.xsd">

    <type name="Yireo\LokiAdminComponents\ProviderHandler\ProviderHandlerResolver">
        <arguments>
            <argument name="providerHandlers" xsi:type="array">
                <item name="foobar" xsi:type="object">Yireo\Example\ProviderHandler\FoobarHandler</item>
            </argument>
        </arguments>
    </type>
</config>
```


