<a href="https://ahmed-abdelhamed.com/en/naqla-for-easyorders/"><img src=".wordpress-org/banner-1544x500.png" alt="Naqla Migrator & Sync for EasyOrders"></a>

# Naqla Migrator & Sync for EasyOrders

[![WordPress.org version](https://img.shields.io/wordpress/plugin/v/naqla-migrator-sync-for-easyorders?label=WordPress.org&logo=wordpress)](https://wordpress.org/plugins/naqla-migrator-sync-for-easyorders/)
[![CI](https://github.com/elalmy/naqla-migrator-sync-for-easyorders/actions/workflows/ci.yml/badge.svg)](https://github.com/elalmy/naqla-migrator-sync-for-easyorders/actions/workflows/ci.yml)
![WordPress 6.4+](https://img.shields.io/badge/WordPress-6.4%2B-21759b)
![PHP 8.0+](https://img.shields.io/badge/PHP-8.0%2B-777bb4)
[![License: GPL v2 or later](https://img.shields.io/badge/license-GPL--2.0--or--later-blue)](LICENSE)

Moves an EasyOrders store to WooCommerce through the official API, then keeps stock, prices and new orders in sync.

**[Product page](https://ahmed-abdelhamed.com/en/naqla-for-easyorders/)** · **[All my products](https://ahmed-abdelhamed.com/en/products/)** · **[About the author](https://ahmed-abdelhamed.com/en/about/)**

## Why this plugin

Moving a store by CSV usually costs you variations, Arabic text, images or search rankings. Naqla reads the store through the EasyOrders API, rebuilds it as native WooCommerce data and redirects the old URLs.

## Features

- **Products and variations** with prices, SKUs, stock, attributes, images and categories.
- **Historical orders** stored as real WooCommerce orders (HPOS) with original dates and Egyptian governorate mapping.
- **Local images** downloaded, deduplicated and converted to WebP.
- **Live sync** on a schedule, with optional stock push back to EasyOrders.
- **Webhook endpoint** protected by a secret, for instant order intake.
- **301 redirects** for migrated products and categories, with CSV export for Rank Math.
- **Dry run and rollback** for every batch.

## Screenshots

| Dashboard and connection | Migration wizard |
| --- | --- |
| ![Dashboard and connection](.wordpress-org/screenshot-1.png) | ![Migration wizard](.wordpress-org/screenshot-2.png) |
| **Live sync and webhook** | **301 redirects** |
| ![Live sync and webhook](.wordpress-org/screenshot-3.png) | ![301 redirects](.wordpress-org/screenshot-4.png) |

## Installation

**From WordPress.org:** in your dashboard open **Plugins → Add New**, search for **Naqla Migrator & Sync for EasyOrders**, then install and activate it. You can also use WP-CLI:

```bash
wp plugin install naqla-migrator-sync-for-easyorders --activate
```

**From GitHub:** download `naqla-migrator-sync-for-easyorders.zip` from the [latest release](https://github.com/elalmy/naqla-migrator-sync-for-easyorders/releases/latest) and upload it under **Plugins → Add New → Upload Plugin**.

Requires WordPress 6.4+ and PHP 8.0+, with WooCommerce 8.0+ active.

## WP-CLI

```bash
wp naqla-eo test                     # check the API connection
wp naqla-eo migrate --type=products  # migrate products
wp naqla-eo sync                     # run a sync now
wp naqla-eo rollback <id>            # undo a batch
```

Declares compatibility with WooCommerce HPOS and Cart & Checkout Blocks.

## Privacy and external services

The plugin talks directly to the EasyOrders API with your own key. There is no server in between. Naqla is an independent project and is not affiliated with EasyOrders.

## بالعربي

<div dir="rtl">

إضافة ووردبريس مجانية بتنقل منتجاتك المتغيرة وصورك وطلباتك من إيزي أوردر إلى ووكومرس عبر الـ API الرسمي، مع مزامنة حيّة وتحويلات 301 تحافظ على روابطك القديمة.

- [الصفحة الرسمية والشرح: نقلة لإيزي أوردر](https://ahmed-abdelhamed.com/naqla-for-easyorders/)
- [كل المنتجات والإضافات اللي بنيتها](https://ahmed-abdelhamed.com/products/)
- [عن أحمد عبد الحميد](https://ahmed-abdelhamed.com/about/)

</div>

## Author

Built by **[Ahmed Abdelhamed](https://ahmed-abdelhamed.com/en/about/)**, a media buyer and WordPress developer. This plugin is one of the [products and free tools](https://ahmed-abdelhamed.com/en/products/) I build from problems I meet in client work.

Found a bug or have an idea? [Open an issue](https://github.com/elalmy/naqla-migrator-sync-for-easyorders/issues). For guides and details, see the [Naqla Migrator & Sync for EasyOrders page](https://ahmed-abdelhamed.com/en/naqla-for-easyorders/).

## License

[GPL-2.0-or-later](LICENSE). Changes are listed in [CHANGELOG.md](CHANGELOG.md).
