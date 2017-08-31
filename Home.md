Welcome to the Zao WooCommerce Wholesale Plugin wiki!

In order to be able to generate a wholesale order, you will first need to [set some wholesale users](#wholesaler-user-role), and to set some products via the [Wholesale Category](#wholesale-category).

Once you do so, you will be able to [create a new order](#new-wholesale-order-page) and select from the wholesale users.

After selecting the wholesale user to associate the order with, you can then add products to the order. The [bulk-product modal](#new-wholesale-order-page-modal) should open automatically after selecting the wholesale user, showing you all the products and variations that have been set to be in one of the [Wholesale Categories](#wholesale-category).

In order to set custom pricing for the wholesale order context, you will need to set the [Wholesale Pricing Margin](#wholesale-pricing-margin) for each product.

---

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Wholesale Category](#wholesale-category)
- [Wholesale Pricing Margin](#wholesale-pricing-margin)
- [Wholesaler User Role](#wholesaler-user-role)
- [Wholesale Sales Reports](#wholesale-sales-reports)
- [New Wholesale Order Page](#new-wholesale-order-page)
  - [New Wholesale Order Page Modal](#new-wholesale-order-page-modal)
- [ShipStation Integration](#shipstation-integration)
- [Things to be on alert for:](#things-to-be-on-alert-for)
- [Things to be aware of:](#things-to-be-aware-of)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Wholesale Category

Plugin comes with a custom taxonomy, "Wholesale Category", which is used to determine which products are displayed in the wholesale order modal.

There are only 2 terms, 'Wholesale Only' (`wholesale-only`) and 'Wholesale + Retail' (`wholesale`). 

Wholesale Only means the product's Catalog visibility is automatically set to *Hidden* when the product is saved. E.g. the product will not be visible on the front-end.

[![Wholesale Category Metabox](images/wholesale-category-metabox.png)](images/wholesale-category-metabox.png)

## Wholesale Pricing Margin

Plugin adds a new input/setting to the product's "General" settings which allows you to add your wholesale margin.

For example, if you have a $100 product, and sell it wholesale for $50, this value should be "2".

[![Wholesale margin product setting](images/wholesale-margin.png)](images/wholesale-margin.png)

The prices will reflect the margin when selecting products in the order add-product modal. If you want to see the original price, simply hover on the price and your browser will display a title tooltip showing the original price.

## Wholesaler User Role

The plugin registers a new user role, "Wholesaler". Only users which have this role will be available for selection in the "New Wholesale Order" page.

## Wholesale Sales Reports

New tab in the WooCommerce Reports page, "Wholesale sales by date".

## New Wholesale Order Page

With this plugin, you can generate wholesale orders. The wholesale order page flow requires selecting a wholesaler first, then the product quantity selector modal will open (which is a replacement for the WooCommmere add-product modal). 

[![New Wholesale Order Page](images/wholesale-order-page.png)](images/wholesale-order-page.png)

### New Wholesale Order Page Modal

With this interface, you can add products (in the [Wholesale Categories](#wholesale-category)) in bulk to your order. You can click on any item in the modal with a green arrow (![green arrow](images/green-arrow-icon.png)) or the items in the sidebar to filter/sort the products by that item. Also keep in mind, any items you add quantity will float to the top. This makes it simpler to review the items you are about to add to your order.

This modal will only display products that:

* Have one of the [Wholesale Categories](#wholesale-category) set.
* Status is set to "publish".

[![New Wholesale Order Page Modal](images/wholesale-order-page-modal.png)](images/wholesale-order-page-modal.png)

## ShipStation Integration

In order to integrate ShipStation, you need to define your [ShipStation](https://www.shipstation.com/) API keys in your site's `wp-config.php` file:

```php
define( 'ZWOOWH_SHIPSTATION_API_KEY', 'XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX' );
define( 'ZWOOWH_SHIPSTATION_API_SECRET', 'XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX' );
```

Once you do this, the ShipStation Rates button will be available:

[![ShipStation Integration Button](images/shipstation-integration.png)](images/shipstation-integration.png)

## Things to be on alert for:

* WooCommerce possibly implementing auto-stock reduction for manual orders, [#13359](https://github.com/woocommerce/woocommerce/issues/13359).

## Things to be aware of:

Inventory for wholesale order products is not automatically adjusted. You will be required to click the "Reduce all product stock levels" button on the wholesale order edit page in order to reduce the stock for items in the order.
