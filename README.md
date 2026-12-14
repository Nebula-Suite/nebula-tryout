# Nebula Tryout

Everything you need to try Nebula in one install, with a sample shop to look at. This is a Composer metapackage: it holds no code, only requirements.

**For trying Nebula only. Never install it on a live shop.** The debug bar is a developer tool and shows internals to every visitor of the storefront. For production, install [`nebula/suite`](https://github.com/Nebula-Suite/nebula-suite) instead.

## Install

From the root of a fresh Magento 2.4.9 install:

```bash
composer require nebula/tryout
bin/magento setup:upgrade
bin/magento cache:clean
```

## Turn on the debug bar

The debug bar is off after install, so it never collects data by surprise. Switch it on:

```bash
bin/magento config:set siteation_debugbar/general/enabled 1
bin/magento cache:clean
```

In developer mode the bar then shows on the storefront. In default or production mode it also needs an access key, see the [debug bar readme](https://github.com/Siteation/magento2-debugbar).

## What it installs

| Package | What it is |
|---|---|
| `nebula/suite` (^1.1) | The Nebula Free suite: admin theme, admin skins, Nebula Storefront, cookie consent and SEO basics |
| `nebula/sample` (^1.0) | The sample shop (Brandt Supply) with theme and content, so the storefront is not empty |
| `nebula/module-theme-switcher` (^1.5) | A theme switcher in the admin, to compare themes quickly |
| `siteation/magento2-debugbar` (^1.6) | A debug bar on the storefront |

## Licence

Free and open source under the dual [OSL 3.0](https://opensource.org/license/osl-3-0) and [AFL 3.0](https://opensource.org/license/afl-3-0) licenses. See [LICENSE.md](LICENSE.md).
