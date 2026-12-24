# ZEVARA Jewellery

A premium jewellery Shopify theme built on top of **Shopify Dawn 16.2.0** (MIT License).

- **Theme name:** ZEVARA Jewellery
- **Author:** Daksh Babbar
- **Version:** 1.0.0
- **Base theme:** Shopify Dawn 16.2.0 (see [LICENSE.md](LICENSE.md))
- **Store:** `zevara-jewels.myshopify.com`
- **Draft theme ID:** `194081996922`
- **Repository:** https://github.com/daksh7064mca25-hub/Shopify-_Theme_Development_2

## Local Development

Run the local Shopify theme preview with theme editor sync:

```sh
shopify theme dev --store zevara-jewels.myshopify.com --theme-editor-sync
```

Preview URL: `http://127.0.0.1:9292`

Run Theme Check:

```sh
shopify theme check --path .
```

## Design Direction

Warm, refined editorial jewellery aesthetic with generous whitespace, fine hairline rules, square corners, and merchant-editable colour schemes and typography:

- **Ivory background:** `#FBF5F2`
- **Blush surface:** `#F3E6DE`
- **Taupe / brown text:** `#3E2F2A`
- **Deep red accent:** `#7A1F2B`
- **Deep burgundy-black:** `#2B171C`
- **Champagne gold:** `#C9A227`
- **Headings:** Playfair Display (serif, scale 110)
- **Body:** Assistant (sans-serif, scale 100)

Base design tokens are defined in `assets/zevara.css` (not yet loaded in `layout/theme.liquid`).

## Build Order

- [x] Foundation (Dawn base, git repo, theme metadata, colour schemes, typography, design tokens)
- [ ] Announcement bar
- [ ] Header
- [ ] Footer
- [ ] Homepage
- [ ] Collection
- [ ] Product
- [ ] Cart drawer
- [ ] Search
- [ ] Pages
- [ ] QA

## License

Based on Shopify Dawn, Copyright (c) 2021-present Shopify Inc. Licensed under the MIT License — see [LICENSE.md](LICENSE.md).
