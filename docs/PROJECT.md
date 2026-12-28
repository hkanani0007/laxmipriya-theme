# LaxmiPriyaDesign: Project Guide

Aa file project no main reference chhe: rules, workflow, theme structure, phase plan ane pending info.
Theme code lakhvana technical rules [AGENTS.md](../AGENTS.md) ma chhe. Badha changes [CHANGELOG.md](CHANGELOG.md) ma lakhay chhe.

## 1. Project info

| Vigat | Value |
|---|---|
| Brand | LaxmiPriyaDesign (premium) |
| Store | qve2x1-y1.myshopify.com |
| Plan | Basic |
| Theme | Horizon 4.5.1 |
| Market / currency | India / INR |
| Products | Kurti (sample: chikan embroidery straight kurta, brand Flipkart par pan chhe) |
| Customers | Indian women ane girls |
| Price range | ₹600 - ₹1200 |
| Logo | `docs/brand/logo.png` (gold, transparent), favicon `docs/brand/favicon.png` |
| WhatsApp / phone | +91 93289 04914 |
| Email | Laxmipriyadesign888@gmail.com |
| Instagram | instagram.com/laxmipriya_design (Settings > Brand mathi aave chhe) |
| Slogan | Tradition in Every Thread |
| Live theme | Horizon `#171218763973` (approval vagar touch nahi) |
| Work theme | Horizon `#171218436293` (unpublished) |

## 2. Rules (hamesha follow karva)

1. Ek samaye ek j phase. Approval vagar navo phase start nahi.
2. Live theme par push ke publish puchhya vagar kyarey nahi. Kaam unpublished theme par.
3. Store data badle (products, pages, menus, settings) eva command pehla puchhvanu.
4. Dar phase pachhi: preview test, CHANGELOG update, git commit.
5. Reviews, discounts, stock count, business details potani rite banavva nahi. Khabar na hoy to puchhvanu.
6. Password, API key, token kyarey project file ke git ma nahi.
7. Friend code vagar edit kari shake evu banavvu: text, image, link badhu theme editor settings ma.
8. Navu banavta pehla existing Horizon section/block shodhvo. Core file ochha ma ochhi badalvi, jethi theme update saral rahe.
9. Existing setting ID, block ID ke option value rename karva nahi. Saved content tuti jay.

## 3. Folder structure (Laravel sathe comparison)

| Shopify | Laravel ma najik nu | Kaam |
|---|---|---|
| `layout/theme.liquid` | `layouts/app.blade.php` | Main HTML shell. `content_for_layout` etle `@yield('content')` |
| `templates/*.json` | Route/controller je view compose kare | Kaya page par kaya sections, kaya order ma |
| `sections/` | Moti Blade partials + admin form | Page na bhag, theme editor thi add/edit thay |
| `blocks/` | Nested Blade components | Section ni andar na nana pieces. `_` thi sharu thata blocks internal chhe |
| `snippets/` | `@include` partials | Reusable code, merchant settings nahi |
| `assets/` | `public/` | CSS, JS, icons. Subfolder nahi chale, build step nathi |
| `config/settings_schema.json` | Config ni definition | Global settings kaya kaya chhe |
| `config/settings_data.json` | Config ni saved values | Colors, fonts vagere ni current value |
| `locales/` | `lang/` | Translations |
| `{% schema %}` | Settings form ni definition | Section/block ni editor fields |
| Metafields | Extra DB columns | Product ma custom fields (fabric, care vagere) |

Moto farak: Shopify ma apni pase controller, DB ke server code nathi. Data Shopify Admin ma chhe ane Liquid fakt tene render kare chhe.

URL automatic chhe: `/products/x` mate `product.json`, `/collections/x` mate `collection.json`, `/pages/x` mate `page.json`.
Custom page mate `page.faq.json` jevi file banavi, Admin ma page par te template select karvani hoy chhe.

## 4. Kaam karvano workflow

**Sauthi important gotcha:** theme editor ma friend je save kare te remote theme ni JSON files ma jay chhe, apna git ma nahi. Juni local JSON push karso to friend na changes overwrite thai jase. Etle pehla pull, pachhi edit.

```powershell
# 1. Store ma kaya themes chhe ane kayo live chhe (fakt read)
shopify theme list --store qve2x1-y1.myshopify.com

# 2. Dar vakhte kaam sharu karta pehla: local badhu commit kari, pachhi editor na changes lavo
git status
shopify theme pull --theme 171218436293 --store qve2x1-y1.myshopify.com
git diff

# 3. Local preview (Shopify temporary development theme banave chhe, live ne asar nahi)
shopify theme dev --store qve2x1-y1.myshopify.com

# 4. Check
shopify theme check

# 5. Unpublished theme par moklo
shopify theme push --theme 171218436293 --store qve2x1-y1.myshopify.com
```

- Navo theme banavvo nahi. Push pehla `theme list` thi confirm karvu ke `171218436293` haju unpublished chhe.
- `--live`, `--allow-live` ane `shopify theme publish` approval vagar vaprva nahi.
- Pull local files overwrite kare chhe, etle pehla commit karvu.
- `docs/` ane root ni `.md` files theme no bhag nathi. Project mate git ma rahe chhe.

**Rollback:** code mate `git revert <commit>`, pachhi unpublished theme par push. Live theme badalta pehla Admin ma teni duplicate copy rakhvi.

### Phase puro kyare ganay

- [ ] `shopify theme check` ma navo error ke warning nathi
- [ ] Mobile (360-390px) ane desktop preview joyu
- [ ] Theme editor ma text/image/link badlay chhe
- [ ] Keyboard focus ane text contrast barabar
- [ ] Khali/lamba text ane image vagar layout tutto nathi
- [ ] CHANGELOG update, git commit

## 5. Audit result (27 Dec 2026)

Horizon 4.5.1 default state ma chhe. Theme Check: 0 errors, 50 warnings. Theme code haju badlyo nathi, etle aa apno baseline chhe.

**Pehlethi chhe:** cart drawer, search, collection filters, variant picker, quick add, product recommendations, accordion (FAQ ma chalse), contact form, email signup, policy links, basic SEO (meta/OG tags, product structured data), Shopify Inbox chat mate jagya, Gujarati locale file (`gu.json`).

**Badalvanu chhe:**

| Shu | Kya | Phase |
|---|---|---|
| Default black/white colors ane Inter font | `config/settings_data.json` | 1 |
| "Welcome to our store" announcement | `sections/header-group.json` | 2 |
| Home page ma fakt hero ane ek product list | `templates/index.json` | 2 |
| Footer ma menu nathi | `sections/footer-group.json` | 2 |
| Footer no "Get exclusive deals..." text: sachu na hoy to badalvo | `sections/footer-group.json` | 2 |
| Social links khali homepage par jay chhe (facebook.com vagere) | `sections/footer-group.json` | 2 |
| "Powered by Shopify" on chhe | `sections/footer-group.json` | 2 |
| Product page ma shipping, return, care info nathi | `templates/product.json` | 3 |
| About, FAQ, Track Order templates nathi | `templates/` | 4 |
| WhatsApp button nathi | Navo nano block/snippet, number setting ma | 4 |

## 6. Phase plan

Status: `TODO`, `IN PROGRESS`, `REVIEW`, `DONE`

| Phase | Kaam | Tamare Admin ma karvanu | Status |
|---|---|---|---|
| 0. Setup | Audit, aa docs, live theme confirm, unpublished theme | CLI login | DONE |
| 1. Design system | Colors, fonts, buttons, spacing, logo | Theme settings > Logo ma `docs/brand/` ni logo ane favicon upload | DONE |
| 2. Header, footer, Home | Announcement, menu layout, hero, collections, brand story | Hero photo, collections, menus, product publish | REVIEW |
| 3. Catalog ane shopping pages | Product fields, variants, tags, metafields, menu plan; Collection, Product, Cart pages | Products, collections, metafields banavva | TODO |
| 4. Info pages | About, Contact, FAQ, Track Order, WhatsApp button | Pages banavi template select karvo | TODO |
| 5. Policies | Privacy, Terms, Shipping, Return/Refund drafts | Review karine Settings > Policies ma mukva | TODO |
| 6. Store workflow guide | Payment, COD, shipping, GST, emails, fulfilment, returns | Lagbhag badhu Admin ma | TODO |
| 7. SEO, analytics, speed, launch | Meta, Search Console, GA4, speed, test orders, checklist | Domain, analytics accounts, final publish | TODO |

Track Order: tracking Shopify na order status page ane shipping email ma male chhe. Page tyan sudhi pahochade, athva courier/tracking app ni link aape. Phase 4 ma nakki karvu.

Policies legal advice nathi. Publish pehla friend e, ane GST mate CA e, review karvu.

### Design system (Phase 1)

Badhu Theme settings ma chhe, code ma nahi. Hex value page ma sidhi lakhva karta palette color vaparvo.

| Palette key | Color | Upyog |
|---|---|---|
| `background` | #FFFBF4 ivory | Page background, dark par text |
| `foreground` | #2F1B10 deep brown | Text, primary button, header |
| `color1` | #6B5344 brown | Input border |
| `color2` | #E6D9C4 beige | Halki border, divider |
| `surface` | #F6EDDE cream | Announcement bar, sold out badge, alag section |
| `gold` | #D9A321 | Fakt decoration ke dark background par. Ivory par text mate nahi (contrast 2.2) |
| `gold_dark` | #8A5A0B | Sale badge, ivory par gold text (contrast 5.7) |

- Heading: Playfair Display. Body, menu, button: Montserrat (logo na "Design" jevo style). Body 16px.
- Corners 4px. Button: primary filled brown, secondary outline.
- Header dark rakhvo: logo na gold ane "Design" text light background par barabar vanchata nathi.

### Home, header, footer (Phase 2)

- Logo ane favicon: store Files ni `logo.png` ane `favicon.png`. Badalva: Theme settings > Logo and favicon.
- Social links: Settings > Brand mathi automatic. Footer ni social links block ma URL nakho to te pehla vaprashe.
- Home order: hero, marquee, products, collections (hidden), brand story, WhatsApp help.
- Hero ma photo na hoy to dark brown background dekhay. Photo Customize > Hero ma mukvo.
- "Shop by collection" section hidden chhe. Collections banya pachhi Customize ma pasand karine show karvu.
- Sale badge asli price ane compare-at price parthi `-20%` batave chhe. Compare-at price sachi juni price j hovi joiye.
- Core Liquid badlayeli files (theme update vakhte dhyan rakhvu): `blocks/_product-card-gallery.liquid`, `blocks/social-links.liquid`, `sections/hero.liquid`.

## 7. Order workflow (Phase 6 ma detail)

1. Customer order kare, prepaid athva COD.
2. Payment confirm thay. COD hoy to WhatsApp/call thi confirm karvu.
3. Pack karo, invoice muko, courier book karo.
4. Admin ma order fulfil karo ane tracking number nakho. Customer ne email jay.
5. Delivery. COD na paisa courier pase thi male, pachhi order paid mark karo.
6. Return aave to policy check, pickup, quality check, pachhi refund/exchange ane restock.

Nakki karvanu: payment gateway, COD charge/limit, courier, shipping rates, GST registration ane rates. Fees ane GST rates badlata rahe chhe, etle Phase 6 ma official source thi check karine j lakhvana.

## 8. Pending info (friend pase thi)

**Phase 1**
- [x] Products, customers, price range, logo

**Phase 2-4 pehla**
- [ ] Product ane banner photos
- [ ] Brand story (sachi vigat)
- [x] Phone ane email
- [x] WhatsApp number
- [ ] Support timing?
- [ ] Products Online Store par publish karva (28 Dec: storefront par 0 dekhay chhe)
- [ ] Store name spelling "Lxmipriyadesign" sudharvu (Settings > General)
- [ ] Kurti fabric, sizes, size chart, colors
- [x] Instagram link

**Phase 5-6 pehla**
- [ ] Legal business name, address
- [ ] GST registered chhe ke nahi (GSTIN chat ma aapvani jarur nathi)
- [ ] Return/exchange rules ane divas
- [ ] Kya deliver karvu, dispatch time, shipping charge, COD joiye ke nahi

## 9. Decisions

| Date | Decision | Karan |
|---|---|---|
| 2026-12-27 | Horizon ne j customize karvu, navo theme nahi | Jaruri features ghana pehlethi chhe |
| 2026-12-27 | Navo theme nahi, hajar unpublished theme `#171218436293` vaparvo | User ni suchna; live safe rahe |
| 2026-12-27 | Logo mathi gold + brown + ivory palette, dark header | Logo dark par spasht dekhay |
