# AWEARCHIVE — Bilingual File Guide / Երկլեզու ֆայլային ուղեցույց

**Branch:** `main` · **Files:** 15 · **Tree:** `c93ac6e79ee200f32bfb0cd3776f3cf864feeaf5`

File-by-file bilingual inventory. Descriptions are orientation notes; detailed line-level behavior requires reading the source and its tests.

Ֆայլ առ ֆայլ երկլեզու ցանկ։ Նկարագրությունները կողմնորոշիչ են․ տողային վարքի մանրամասն բացատրության համար պետք է ուսումնասիրել աղբյուրը և դրա թեստերը։

## Inventory / Ֆայլերի ցանկ

### `_headers`
- **HY:** Supporting project file; exact behavior is determined by its contents and references.
- **EN:** Օժանդակ նախագծային ֆայլ․ ճշգրիտ դերը որոշվում է բովանդակությամբ և հղումներով։
- **Blob:** `ef12b33271ad8832e20ea9fd9fd98565b4365e07` · **Bytes:** 238

### `admin.html`
- **HY:** Browser page or UI structure։
- **EN:** Browser page or UI structure.
- **Blob:** `1ceac7c23f27724b58b1651ba24b7e83cf8a3438` · **Bytes:** 15084

### `awe-dev.html`
- **HY:** Browser page or UI structure։
- **EN:** Browser page or UI structure.
- **Blob:** `34f4f0a3352751dc98a8d9633af87172893847fa` · **Bytes:** 3579

### `awe-player.html`
- **HY:** Browser page or UI structure։
- **EN:** Browser page or UI structure.
- **Blob:** `551463a1ab30b845b5c5d1bc63929eea8357a9d2` · **Bytes:** 3035

### `functions/_middleware.js`
- **HY:** Application logic or browser behavior։
- **EN:** Application logic or browser behavior.
- **Blob:** `380d3b7b1e3d71a230afa5c770e5c6226cbe6cac` · **Bytes:** 1374

### `functions/_shared/auth.js`
- **HY:** Application logic or browser behavior։
- **EN:** Application logic or browser behavior.
- **Blob:** `46762b461865bdc049bc8d94efbfdb67ddcd29e5` · **Bytes:** 1355

### `functions/_shared/github.js`
- **HY:** Application logic or browser behavior։
- **EN:** Application logic or browser behavior.
- **Blob:** `36945b0a43f8b339034b8d80edd715b6661c1db6` · **Bytes:** 2331

### `functions/api/admin/[[path]].js`
- **HY:** Application logic or browser behavior։
- **EN:** Application logic or browser behavior.
- **Blob:** `9a5b1525565a7e4e77a366a2edcdbf1ce86fadad` · **Bytes:** 4874

### `functions/api/admin/analytics.js`
- **HY:** Application logic or browser behavior։
- **EN:** Application logic or browser behavior.
- **Blob:** `989bb6ef8521502e1f742e72fe45592fdf1c7236` · **Bytes:** 1555

### `index.html`
- **HY:** Browser page or UI structure։
- **EN:** Browser page or UI structure.
- **Blob:** `4fe5e3480d5f864b3cde795e2f604f6f3e35dcfb` · **Bytes:** 4248

### `media-editor.html`
- **HY:** Browser page or UI structure։
- **EN:** Browser page or UI structure.
- **Blob:** `0c861c9af984bbeabb6dc55d5f4172cb8b036557` · **Bytes:** 4779

### `README.md`
- **HY:** Նախագծի նկարագրություն և օգտագործման ուղեցույց։
- **EN:** Project description and usage guide.
- **Blob:** `b2b888b60b835eb3688f0bd7a5ca9d954daab0d3` · **Bytes:** 4439

### `robots.txt`
- **HY:** Supporting project file; exact behavior is determined by its contents and references.
- **EN:** Օժանդակ նախագծային ֆայլ․ ճշգրիտ դերը որոշվում է բովանդակությամբ և հղումներով։
- **Blob:** `fb2785ac1a5f4798f5281b5068f9ea5a4c154b3b` · **Bytes:** 57

### `web-player.html`
- **HY:** Browser page or UI structure։
- **EN:** Browser page or UI structure.
- **Blob:** `61d54bde331dadff401a7c0425feb12cc7077866` · **Bytes:** 2479

### `wrangler.toml`
- **HY:** Configuration/data file։
- **EN:** Configuration/data file.
- **Blob:** `bb2a78474a29894da2238bb240a653e3bdf563b0` · **Bytes:** 79

## Line-by-line standard / Տող առ տող չափանիշ

For each text source, companion notes must map physical line ranges to purpose, inputs, outputs, dependencies, side effects, and security considerations in Armenian and English. Do not add inline comments to generated, minified, lock, binary, or data artifacts if that risks breaking them.

Յուրաքանչյուր տեքստային աղբյուրի համար ուղեկից նշումները պետք է ֆիզիկական տողերի միջակայքերը կապեն նպատակի, մուտքերի, ելքերի, կախվածությունների, կողմնակի ազդեցությունների և անվտանգության նկատառումների հետ՝ հայերեն ու անգլերեն։ Generated, minified, lock, binary կամ data ֆայլերում inline մեկնաբանություններ մի ավելացրեք, եթե դա կարող է վնասել դրանց։