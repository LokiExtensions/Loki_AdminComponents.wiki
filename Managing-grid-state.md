Each grid has a state (based on the class `Yireo\LokiAdminComponents\Grid\State`) which keeps track of the current page, limit, search and possibly other parameters. The state is simply saved to the admin session.

# Using state
Do **not** inject the class `Yireo\LokiAdminComponents\Grid\State` directly, because this will cause singleton behaviour where your grid will potentially share session data with another grid. Instead, inject `Yireo\LokiAdminComponents\Grid\StateManager` and use its `get(string $namespace):State` method to fetch the state that belongs to your namespace.

If you want to use additional parameters, just call upon the `Yireo\LokiAdminComponents\Grid\State` methods `get()` and `save()` to retrieve and/or store your parameter.

# Namespacing your grid
