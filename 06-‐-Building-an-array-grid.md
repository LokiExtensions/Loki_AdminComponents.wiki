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
                    <argument name="provider" xsi:type="string">Yireo\Example\Provider\ArrayProvider</argument>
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

# Create the array provider class
Next, create the array provider class (in the example above, `Yireo\Example\Provider\ArrayProvider`. This class needs to implement the interface `Yireo\LokiAdminComponents\Provider\ArrayProviderInterface`. In the following example, composer packages are fetched from the Yireo Composer API and displayed in a grid.

```php
<?php
declare(strict_types=1);

namespace Yireo\Example\Provider;

use GuzzleHttp\Client;
use Yireo\LokiAdminComponents\Provider\ArrayProviderInterface;

class ArrayProvider implements ArrayProviderInterface
{
    public function __construct(
        private Client $client
    ) {
    }

    public function getColumns(): array
    {
        return [
            'package_name' => 'Composer package',
            'version' => 'Version',
            'release_date' => 'Release date'
        ];
    }

    public function getData(): array
    {
        $response = $this->client->get('https://composer.yireo.com/packages.json');
        $composerData = json_decode($response->getBody()->getContents(), true);

        $rows = [];

        foreach ($composerData['packages'] as $packageName => $packageVersions) {
            foreach ($packageVersions as $packageVersion) {
                if (str_starts_with($packageVersion['version'], 'dev-')) {
                    continue;
                }

                $rows[] = [
                    'package_name' => $packageName,
                    'version' => $packageVersion['version'],
                    'release_date' => $packageVersion['release_date'],
                ];
            }
        }

        return $rows;
    }
}
```

# Done
If you refresh the cache, you should now have a workable grid.
