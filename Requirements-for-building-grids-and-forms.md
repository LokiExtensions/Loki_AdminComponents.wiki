In this wiki, we assume that you are an experienced Magento developer that knows how to build a Magento module that is able to display a page in the admin.

To continue with all examples in this wiki, first build your own Magento module with the following base elements:

- `etc/module.xml` module defition file;
- `registration.php` module registration file;
- `etc/adminhtml/routes.xml` to define your own route in the admin;
- Backend controller class that renders a page via the XML layout;
- `etc/acl.xml` file for proper permissions;
- Optionally `etc/adminhtml/menu.xml` file to bring users to your backend page;
- Optionally `composer.json` for installing this module via composer;

And last but not least, an XML layout file that allows adding content to your specific page. This is where we kick
off the Loki story. Below, we assume this file to be called `view/adminhtml/layout/example.xml`.

In the examples in this wiki, we are assuming a layout file `view/adminhtml/layout/example.xml` to be used to display output on the page.