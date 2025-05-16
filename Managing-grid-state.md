Each grid has a state (based on the class `Yireo\LokiAdminComponents\Grid\State`) which keeps track of the current page, limit, search and possibly other parameters. The state is simply saved to the admin session.

# Using state
Do **not** inject the class `Yireo\LokiAdminComponents\Grid\State` directly, because this will cause singleton behaviour where your grid will potentially share session data with another grid. Instead, inject `Yireo\LokiAdminComponents\Grid\StateManager` and use its `get(string $namespace):State` method to fetch the state that belongs to your namespace.

If you want to use additional parameters, just call upon the `Yireo\LokiAdminComponents\Grid\State` methods `get()` and `save()` to retrieve and/or store your parameter.

# Namespacing your grid
By default, the block its layout name (which is unique) is used to set the namespace of a grid block. For example, in the case below, the namespace is set to `loki_admin_products.grid`.

```xml
<block name="loki_admin_products.grid" ...>...</block>
```

However, you can also override this with the block argument `namespace`. This can be handy, because in the LokiAdminComponents the namespace is also used to retrieved stored UI bookmark configurations (as managed by the Magento core). In the example below, the namespace is set to `product_listing`, which makes sure that values like column ordering are shared between this LokiAdminComponents grid and the regular Magento products grid:

```xml
<block name="loki_admin_products.grid" ...>
    <arguments>
        <argument name="namespace" xsi:type="string">product_listing</argument>
    </arguments>
</block>
```