# Grid block arguments

A grid block can be supplied with the following XML arguments:

- `provider` (required): A class supported by available provider handlers, like collections, repositories or array providers.
- `provider_handler`: A string pointing to the provider handler. Often this is not needed. But it can be used if the automatic detection fails.
- `namespace`: A namespace that could correspond with the UI Bookmark name of a core grid. If you don't need UI Bookmark behaviour, you could skip this.
- `cell_templates`: A listing of PHTML templates where the name of the `item` resembles the name of the column.

Example configuration of cell templates:
```xml
<block name="loki_admin_example_array_grid.grid">
    <arguments>
        <argument name="provider" xsi:type="string">Yireo\Example\Provider\ExampleProvider</argument>
        <argument name="cell_templates" xsi:type="array">
            <item name="foobar" xsi:type="string">Yireo_Example::grid/cell/foobar.phtml</item>
        </argument>
    </arguments>
</block>
```