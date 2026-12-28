# Changelog

Dar change ahi lakhvo, navu sauthi upar. Format:

```
## YYYY-MM-DD: Phase N, title
- Shu badlyu ane kem
- Files:
- Admin ma manual step:
- Test: shu check karyu ane result
- Pushed to: theme name/ID athva "local only"
```

## 2026-12-29: Product card photo moto ane pura

- Card photo have original 3:4 ratio ma, crop nathi. Collection ane search page par desktop card size `large`.
- Files: `templates/*.json`
- Admin ma manual step: badha product photos 3:4 ratio ma (ochha ma ochha 1200x1600) mukva
- Test: collection page 1280px ane 390px, Theme Check
- Pushed to: fakt temporary development theme (`theme dev` preview)

## 2026-12-28: Phase 2, header, footer, Home, product card

- Home na sections, dark footer (logo, menu, contact, email signup), WhatsApp links, store na logo/favicon/Instagram.
- Product card badhe sarkhu: portrait photo, sale price pehla, asli discount `-%` badge, mobile quick add.
- Files: `templates/*.json`, `sections/header-group.json`, `sections/footer-group.json`, `config/settings_data.json`, `sections/hero.liquid`, `blocks/social-links.liquid`, `blocks/_product-card-gallery.liquid`
- Admin ma manual step: products publish, hero photo, collections, menus, store name spelling
- Test: Theme Check 0 errors, 50 warnings. Local preview 1280px ane 390px, mobile menu, footer: OK. Sale badge ane asli product card test baki, karan ke storefront par product nathi.
- Pushed to: fakt temporary development theme (`theme dev` preview)

## 2026-12-27: Phase 1, design system

- Logo mathi palette, fonts, buttons, badges, corners ane logo size set karya. Header dark brown, announcement bar cream.
- Files: `config/settings_data.json`, `sections/header-group.json`, `docs/brand/logo.png`, `docs/brand/favicon.png`, `docs/PROJECT.md`
- Admin ma manual step: Theme settings > Logo ma logo ane favicon upload
- Test: `shopify theme check` 0 errors, 50 warnings (baseline jetla j). Contrast check karyu. Browser preview haju baki.
- Pushed to: local only

## 2026-12-27: Phase 0, audit ane project docs

- Horizon 4.5.1 no audit karyo ane project docs banavya. Theme code ma koi change nathi.
- Files: `CLAUDE.md`, `docs/PROJECT.md`, `docs/CHANGELOG.md`
- Admin ma manual step: nathi
- Test: `shopify theme check`, 0 errors, 50 warnings (baseline)
- Pushed to: local only
