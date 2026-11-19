# nebula/sample-theme

The Brandt Supply skin for the Nebula NFT storefront on Nebula Free. A Magento module that requires `nebula/magento2-nft-core` only. No templates, no layout XML, no Tailwind utilities.

## What it holds

* `view/frontend/skins/sample.json`, registered in `etc/di.xml` under the `skins` argument of the NFT skin registry. Skin key `sample`.
* The construction look: orange primary, ink secondary, warm beige surfaces, condensed headings. Tokens, fonts, Free variant picks and layout flags. The skin is light only; the surfaces stay light under the dark class.
* `view/frontend/web/css/module.css`, the construction skin rules scoped to `data-nft-skin="sample"`: header, department tiles, product cards, PDP, footer and the home sections.
* Self hosted IBM Plex Sans, IBM Plex Mono and Barlow Condensed (700), with their OFL licences.
* `i18n/en_US.csv`, `en_GB.csv` and `en_IE.csv`: the product page "More Information" tab reads "Specifications", as on construction. It applies to the whole store view.

## Activation

The manifest is flagged `"default": true` with `"order": 5`, below the shipped default skin (10). A store view with no stored `nebula_nft/skin/active` uses this skin with no config write. A store view where someone picked a skin keeps that choice. On the test shop, `module:enable` plus `setup:upgrade` was enough; no extra cache clean was needed.

## Free variants only

| Slot | Pick |
| --- | --- |
| header | classic |
| menu | inline |
| footer | columns |
| card | framed |
| gallery | thumbs-below |
| pdp-details | tabs |

Flags: `subcats: chips`, `product-media: packshot`, `category-card: row`, `footer-columns-layout: inline`.

A Pro variant key would not fail; it falls back to the registry default on Free, so the skin names none.

## Refreshing the fonts

Run `bin/magento nebula:nft:skin-fonts:download sample --force` in a shop where the module is installed. It rewrites the files in `view/frontend/web/fonts` and the marked block in `module.css`.
