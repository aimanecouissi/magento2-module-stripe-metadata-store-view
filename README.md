# AimaneCouissi_StripeMetadataStoreView

[![Latest Stable Version](http://poser.pugx.org/aimanecouissi/module-stripe-metadata-store-view/v)](https://packagist.org/packages/aimanecouissi/module-stripe-metadata-store-view) [![Total Downloads](http://poser.pugx.org/aimanecouissi/module-stripe-metadata-store-view/downloads)](https://packagist.org/packages/aimanecouissi/module-stripe-metadata-store-view) [![Magento Version](https://img.shields.io/badge/magento-2.4.x-E68718)](https://packagist.org/packages/aimanecouissi/module-stripe-metadata-store-view) [![License](http://poser.pugx.org/aimanecouissi/module-stripe-metadata-store-view/license)](https://packagist.org/packages/aimanecouissi/module-stripe-metadata-store-view) [![PHP Version Require](http://poser.pugx.org/aimanecouissi/module-stripe-metadata-store-view/require/php)](https://packagist.org/packages/aimanecouissi/module-stripe-metadata-store-view)

Adds Magento store view metadata to Stripe PaymentIntents. The module includes the order's store view name in the Stripe
metadata payload created for Magento orders.

## Installation

```bash
composer require aimanecouissi/module-stripe-metadata-store-view
bin/magento module:enable AimaneCouissi_StripeMetadataStoreView
bin/magento setup:upgrade
bin/magento cache:flush
```

## Usage

When Stripe PaymentIntent metadata is built for an order, the module adds a `Store View` metadata entry containing the
Magento store view name. The metadata appears with the rest of the payment metadata in Stripe for payments created
through the Stripe module.

## Uninstall

```bash
bin/magento module:disable AimaneCouissi_StripeMetadataStoreView
composer remove aimanecouissi/module-stripe-metadata-store-view
bin/magento setup:upgrade
bin/magento cache:flush
```

## Changelog

See [CHANGELOG](CHANGELOG.md) for all recent changes.

## License

[MIT](LICENSE)
