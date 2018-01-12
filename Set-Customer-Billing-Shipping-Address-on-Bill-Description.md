You can set Customer Billing/Shipping Address on Bill Description.

Step: 

1. Edit file: billplzWoo.php
2. After this line:

```php
$desc = sprintf(__('Order %s', 'woocommerce'), $order->get_order_number()) . " - " . implode(', ', $item_names);
```

Add this line:

```php
$desc = $order->get_billing_address_1() .' '. $order->get_billing_address_2().' '. $order->get_billing_city().' '. $order->get_billing_state().' '. $order->get_billing_postcode().' '. $order->get_billing_country();
```

3. Save!

Note: You may change "billing" to "shipping" if you want to capture the shipping address instead of billing address.