# nebula/sample-theme

The Hollin Yard Supply skin for the Nebula NFT storefront on Nebula Free. A Magento module that requires `nebula/magento2-nft-core` only. No templates, no layout XML, no Tailwind utilities.

## What it holds

* `view/frontend/skins/sample.json`, registered in `etc/di.xml` under the `skins` argument of the NFT skin registry. Skin key `sample`.
* Tokens for light and dark (spruce primary, amber secondary, safety yellow tertiary for chips), fonts, Free variant picks and layout flags.
* `view/frontend/web/css/module.css`, holding the `@font-face` block written by `bin/magento nebula:nft:skin-fonts:download sample` and the grid for the home "Shop by trade need" tiles.
* Self hosted Public Sans (400, 600) and Archivo (700) from Fontsource, with their OFL licences.

## Activation

The manifest is flagged `"default": true` with `"order": 5`, below the shipped default skin (10). A store view with no stored `nebula_nft/skin/active` uses this skin with no config write. A store view where someone picked a skin keeps that choice. On the test shop, `module:enable` plus `setup:upgrade` was enough; no extra cache clean was needed.

## Free variants only

| Slot | Pick |
| --- | --- |
| header | compact |
| menu | inline |
| footer | columns |
| card | framed |
| gallery | thumbs-below |
| pdp-details | tabs |

Flags: `header-position: sticky`, `subcats: chips`, `category-card: row`, `footer-columns-layout: inline`.

A Pro variant key would not fail; it falls back to the registry default on Free, so the skin names none.

## Refreshing the fonts

Run `bin/magento nebula:nft:skin-fonts:download sample --force` in a shop where the module is installed. It rewrites the files in `view/frontend/web/fonts` and the marked block in `module.css`.
