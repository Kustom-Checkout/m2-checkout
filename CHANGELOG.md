# Changelog

## 3.2.0 / 2026-12-09

### Affected packages

| Package                         | From   | To     |
|---------------------------------|--------|--------|
| kustom/module-kco               | 12.5.1 | 12.6.0 |

### Breaking changes
* None

### Features / changes
* KUSTOM-103: New command `bin/magento kustom:kco:push <kustom_order_id>` runs the push for an order Kustom stopped pushing for, including orders older than 48 hours

### Fixes
* None

## 3.1.1 / 2026-12-09

### Affected packages

| Package                         | From   | To     |
|---------------------------------|--------|--------|
| kustom/module-kco               | 12.5.0 | 12.5.1 |
| kustom/module-kss               | 3.2.2  | 3.2.3  |

### Breaking changes
* None

### Features / changes
* None

### Fixes
* KUSTOM-130: Fixed "Shipping method does not match" and double shipping fees when Kustom Shipping Assistant (KSS) is turned off while a checkout is open
* KUSTOM-125: Fixed the shipping method mismatch error when a customer returns from the cart and pays

## 3.1.0 / 2026-11-26

### Affected packages

| Package                         | From   | To     |
|---------------------------------|--------|--------|
| kustom/module-kco               | 12.4.5 | 12.5.0 |
| kustom/module-logger            | 3.1.0  | 3.2.0  |

### Breaking changes
* None

### Features / changes
* KUSTOM-123: Added support for recurring payments: implement `Klarna\Kco\Api\RecurringResolverInterface` to mark carts as recurring
* KUSTOM-123: The recurring token is stored encrypted in new table `kustom_customer_token`; new column `klarna_kco_quote.is_recurring` marks recurring checkouts
* KUSTOM-123: Added command `kustom:recurring:recover-token` to store the token of existing recurring orders
* KUSTOM-123: `recurring_token` is redacted in `klarna_logs` and `klarna.log`; more keys can be added through the `sensitiveKeys` di argument

### Fixes
* KUSTOM-123: Fixed error 500 on `kco/api/getAddresses` when an address has no region

## 3.0.3 / 2026-11-25

### Affected packages

| Package                         | From   | To     |
|---------------------------------|--------|--------|
| kustom/module-kco               | 12.4.4 | 12.4.5 |

### Breaking changes
* None

### Features / changes
* KUSTOM-128: New nullable column `klarna_kco_quote.validated_at` stores when the validate callback last succeeded, to time the 5-minute lock

### Fixes
* KUSTOM-129: Addresses Magento cannot save are now rejected in the validate callback so the customer can correct them
* KUSTOM-127: Push and confirmation reuse the shipping rate accepted at validate instead of collecting rates again
* KUSTOM-128: Shipping method changes and order updates from the Magento checkout page are refused for 5 minutes after validate and once the order exists
* KUSTOM-128: Changes made inside the Kustom checkout are not affected

## 3.0.2 / 2026-11-13

### Affected packages

| Package                         | From   | To     |
|---------------------------------|--------|--------|
| kustom/module-base               | 12.0.1 | 12.0.2 |
| kustom/module-orderlines               | 3.1.2  | 3.2.0  |

### Breaking changes
* None

### Features / changes
* KUSTOM-124: Added Calculator\Shipping::getTaxRateByOrder() to get the shipping tax rate Magento applied to an order

### Fixes
* KUSTOM-124: Fixed shipping tax rate on capture and refund to use the rate Magento applied
* KUSTOM-124: Fixed shipping tax sent on captures without shipping
* KUSTOM-124: Fixed item amounts on captures and refunds of part of the ordered quantity
* KUSTOM-124: Passed the discount tax compensation of the invoice and credit memo item to the order lines

## 3.0.0 / 2026-10-12

### Affected packages

| Package                         | From   | To     |
|---------------------------------|--------|--------|
| kustom/module-admin-settings    | 1.4.0  | 2.0.0  |
| kustom/module-backend           | 12.0.0 | 12.0.1 |
| kustom/module-base              | 12.0.0 | 12.0.1 |
| kustom/module-kco               | 12.4.2 | 12.4.4 |
| kustom/module-kss               | 3.2.1  | 3.2.2  |
| kustom/module-orderlines        | 3.1.1  | 3.1.2  |
| kustom/module-support           | 3.1.1  | 3.1.2  |

### Breaking changes
* KUSTOM-118: Ended support for Klarna Payments (KP), On-site Messaging (OSM),  
  Sign in with Klarna (SIWK) and Klarna Express Checkout (KEC)
* KUSTOM-118: Removed module-payments, module-payments-graph-ql, module-osm and module-siwk
* KUSTOM-118: Removed module-plugins-api and module-klarna-api
* KUSTOM-118: Removed their admin configuration, related classes, and dependencies

### Features / changes
* None

### Fixes
* None

## 2.1.1-p1 / 2026-11-13

### Affected packages

| Package                         | From   | To     |
|---------------------------------|--------|--------|
| kustom/module-base               | 12.0.0 | 12.0.0-p1 |
| kustom/module-orderlines               | 3.1.1  | 3.1.1-p2  |

### Breaking changes
* None

### Features / changes
* KUSTOM-124: Added Calculator\Shipping::getTaxRateByOrder() to get the shipping tax rate Magento applied to an order

### Fixes
* KUSTOM-124: Fixed shipping tax rate on capture and refund to use the rate Magento applied
* KUSTOM-124: Fixed shipping tax sent on captures without shipping
* KUSTOM-124: Fixed item amounts on captures and refunds of part of the ordered quantity
* KUSTOM-124: Passed the discount tax compensation of the invoice and credit memo item to the order lines

## 2.1.0 / 2026-09-10

### Affected packages

| Package                         | From   | To     |
|---------------------------------|--------|--------|
| kustom/module-admin-settings    | 1.3.0  | 1.4.0  |
| kustom/module-kco               | 12.1.1 | 12.4.2 |
| kustom/module-kss               | 3.2.0  | 3.2.1  |

### Breaking changes
* None

### Features / changes
* KUSTOM-43: Admin config and support for auto-capture payments.
* KUSTOM-121: Deprecated `Klarna\Kco\Model\Tax` in favor of `ShippingMethodGateway\ShippingTax`
* KUSTOM-122: Order creation is locked per Kustom order id in the confirmation and push controllers.
* KUSTOM-122: The lock always uses the database locker, so it also works on multi-node setups.
* KUSTOM-122: Push returns 503 when a concurrent call is still creating the order, so Kustom retries.

### Fixes
* KUSTOM-121: Fixed infinite loop in tax calculation by removing checkout session usage
* KUSTOM-121: Skipped KSS tax update when Kustom Checkout is disabled for the store
* KUSTOM-121: Aligned tax calculator plugin signatures with Magento core
* KUSTOM-122: Fix duplicate Magento orders from concurrent confirmation and push calls.
* KUSTOM-122: Fix the success page error when the order was created by a concurrent call.
* KUSTOM-122: Fix mail errors stopping the push before the order state is updated.
* KUSTOM-122: PHPUnit tests fixed

## 2.0.0 / 2026-09-10

### Affected packages

| Package                         | From   | To     |
|---------------------------------|--------|--------|
| kustom/module-admin-settings    | 1.2.0  | 1.3.0  |
| kustom/module-backend           | 11.1.0 | 12.0.0 |
| kustom/module-base              | 11.1.1 | 12.0.0 |
| kustom/module-kco               | 12.1.1 | 12.2.0 |
| kustom/module-kss               | 3.1.0  | 3.2.0  |
| kustom/module-orderlines        | 3.1.0  | 3.1.1  |
| kustom/module-osm               | 4.1.0  | 4.1.1  |
| kustom/module-payments          | 10.1.0 | 10.1.1 |
| kustom/module-payments-graph-ql | 3.1.0  | 3.1.1  |
| kustom/module-siwk              | 1.1.0  | 1.1.1  |
| kustom/module-support           | 3.1.0  | 3.1.1  |

### Breaking changes

* KUSTOM-89: Removed deprecated class `Klarna\Base\Helper\KlarnaConfig`, `Klarna\Base\Helper\KlarnaConfig`
  and `Klarna\Base\Api\OrderAuthorizedPaymentMethodInterface` along with references
* KUSTOM-89: OrderInterface updated `Klarna\Base\Api\OrderInterface`

### Features / changes

* KUSTOM-96: Support for the full checkout feature
* KUSTOM-89: Read and store additional shipping details from Kustom order's
  `selected_shipping_option` (Order Management API response) — including carrier, tosId,
  and pickup location name alongside the raw `selected_shipping_option` object as JSON.
* KUSTOM-89: Added `tos_id`, `shipping_carrier`, `shipping_location_name` and `selected_shipping_option`
  columns to `klarna_core_order` to store TMS (e.g. Ingrid) shipping option data from the placed Kustom
  order, and exposed them in the admin order payment info section.
* KUSTOM-89: Added a per-store admin setting to optionally send `options.tms_configuration_override.disabled`
  on checkout create/update requests, for merchants migrating from a standalone Ingrid iframe integration.
* KUSTOM-89: A new admin field ("Disable TMS configuration override") under Kustom Checkout → Shipping Options,
  for merchants migrating from a standalone Ingrid (or other TMS) iframe integration.

### Fixes

* KUSTOM-89: Fixed an issue where certain pickup point delivery methods (e.g. PickUpStore, BoxUnreg)
  weren't being recognized during Kustom checkout, and corrected the pickup point name shown to customers
  to reflect the actual location instead of a generic shipping method name.

## 1.2.1 / 2026-08-10

### Affected packages

| Package                         | From   | To     |
|---------------------------------|--------|--------|
| kustom/module-kco               | 12.1.0 | 12.1.1 |
| kustom/module-base              | 11.1.0 | 11.1.1 |

### Breaking changes

* None

### Features / changes

* KUSTOM-6: Hyvä theme compatibility support.

### Fixes

* KUSTOM-46: Fix where product names and space cause problems with new Kustom module.

## 1.2.0 / 2026-06-26

### Affected packages

| Package                         | From    | To     |
|---------------------------------|---------|--------|
| kustom/module-admin-settings    | 1.1.4   | 1.2.0  |
| kustom/module-backend           | 11.0.18 | 11.1.0 |
| kustom/module-base              | 11.0.17 | 11.1.0 |
| kustom/module-kco               | 12.0.23 | 12.1.0 |
| kustom/module-klarna-api        | 1.0.8   | 1.1.0  |
| kustom/module-kss               | 3.0.17  | 3.1.0  |
| kustom/module-logger            | 3.0.9   | 3.1.0  |
| kustom/module-orderlines        | 3.0.17  | 3.1.0  |
| kustom/module-osm               | 4.0.17  | 4.1.0  |
| kustom/module-payments          | 10.0.19 | 10.1.0 |
| kustom/module-payments-graph-ql | 3.0.19  | 3.1.0  |
| kustom/module-plugins-api       | 1.0.6   | 1.1.0  |
| kustom/module-siwk              | 1.0.15  | 1.1.0  |
| kustom/module-support           | 3.0.15  | 3.1.0  |

### Breaking changes

* None

### Features / changes

* KUSTOM-92: Refactored push controller to rely a little less on exceptions for logic flows. Also
  removed logic to cancel orders on error since this isn't desired in the first place. Considering
  exceptions are anyway unreliable for logic flows this has huge risk of prematurely cancelling
  successfully placed orders. Applied similar changes also in confirmation controller.
* KUSTOM-93: Loosened up PHP version constraint to allow installing the packages on Magento 2.4.9
  and PHP 8.5. Adjusted integration and unit tests in the packages to run on currently supported
  Magento, PHP and PHPUnit versions.
* KUSTOM-94: Updated labels and strings from Klarna to Kustom in few places.

### Fixes

* KUSTOM-78: Fixed issue with shipping info API request passing incorrect request body when no tracking
  info is passed during capture
* KUSTOM-90: Updated workflow implementation to reset data on the workflow instance when new order
  id is set, to prevent existing data from causing issues for example in loops.

## 1.1.3 / 2026-04-30

* KUSTOM-52 Disable Sign in with Klarna (SIWK) - [DEPRECATED] - admin-settings:1.1.3
* KUSTOM-54 Fixed a type error that could cause checkout to fail when address prefill was used. - kco:12.0.21
* KUSTOM-55 Fixed an issue where no error message was shown when a Klarna API exception occurred - base:11.0.17
* KUSTOM-56 Fixed sanitization of merchant checkbox labels to preserve spaces and special characters - admin-settings:1.1.3
* KUSTOM-57 Cleanup leftover debugging code - backend:11.0.18
* KUSTOM-63 Fixed compatibility with PKSA-y2cr-5h3j-g3ys Security Advisory - siwk:1.0.15
* KUSTOM-68 Fixed guzzlehttp/guzzle compatibility for Magento versions earlier than 2.4.5 - base:11.0.17, klarna-api:1.0.8
* KUSTOM-76 Fix Shipping amount does not match for order between Kustom and Magento - kco:12.0.22
* [KUSTOM-58][KUSTOM-77][KUSTOM-82][KUSTOM-83][KUSTOM-84] Fix Orders instantly cancelled by api because of uncaught exceptions kco:12.0.22
* KUSTOM-88 DEPRECATED Hide/Disable Klarna Payments, On-Site Messaging and Express Checkout - admin-settings:1.1.4
* KUSTOM-20 Fix broken merchant portal link in order detail page - base:11.0.17
* KUSTOM-83 Fix Magento cancel status if klarna order is cancelled

## 1.1.2 / 2026-02-24

* KUSTOM-42 Removed obsolete "Client identifier" field from API credentials in admin configuration panel
* KUSTOM-49 Fixed critical error around logging address data into file when updating logged in user address
* KUSTOM-51 Changed the direct linking to Kustom's merchant portal on the admin panel
