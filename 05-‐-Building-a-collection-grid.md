# Adding XML layout
Within the layout file `view/adminhtml/layout/example.xml`, add the following:

```xml
<?xml version="1.0"?>
<page xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:module:View/Layout:etc/page_configuration.xsd">
    <update handle="loki_admin_components_grid"/>

    <body>
        <referenceContainer name="content">
            <block
                name="loki_admin_example.grid"
                template="Yireo_LokiAdminComponents::grid.phtml">
                <arguments>
                    <argument name="provider" xsi:type="string">Magento\Eav\Model\ResourceModel\Entity\Type\Collection</argument>
                </arguments>
            </block>
        </referenceContainer>
    </body>
</page>
```

# Transforming the grid block into a Loki Component
Next, transform the grid block into a Loki Component, by creating a file `etc/loki_components.xml` with the following content:

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<components xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:module:Yireo_LokiComponents:etc/loki_components.xsd">
    <component
        name="loki_admin_example.grid"
        viewModel="Yireo\LokiAdminComponents\Component\Grid\GridViewModel"
        repository="Yireo\LokiAdminComponents\Component\Grid\GridRepository">
    </component>
</components>
```

# Done
If you refresh the cache, you should now have a workable grid.
