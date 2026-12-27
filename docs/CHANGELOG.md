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
