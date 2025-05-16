# Grid block arguments

A grid block can be supplied with the following XML arguments:

- `provider` (required): A class supported by available provider handlers, like collections, repositories or array providers.
- `provider_handler`: A string pointing to the provider handler. Often this is not needed. But it can be used if the automatic detection fails.
- `namespace`: A namespace that could correspond with the UI Bookmark name of a core grid. If you don't need UI Bookmark behaviour, you could skip this.
- `resource_model`: By default, a repository handler is unable to retrieve column-information from the repository. By providing the classname for the `resource_model`, you can help the repository handler determine things automatically. This, or you need to supply the columns in a different way.
- `columns`: By default, the grid tries to display all available columns, but this might include columns that you don't want to display. By adding the `columns` property, you can add your own columns to the grid instead.
- `cell_templates`: A listing of PHTML templates where the name of the `item` resembles the name of the column.

# Example configuration of columns
```xml
<block name="loki_admin_example_array_grid.grid">
    <arguments>
        <argument name="provider" xsi:type="string">Yireo\Example\Provider\ExampleProvider</argument>
        <argument name="columns" xsi:type="array">
            <item name="id" xsi:type="string">ID</item>
            <item name="name" xsi:type="string">Name</item>
            <item name="description" xsi:type="string">Description</item>
        </argument>
    </arguments>
</block>
```

# Example configuration of cell templates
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