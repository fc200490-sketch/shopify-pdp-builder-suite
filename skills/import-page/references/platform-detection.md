# Platform detection — heuristics

Leggi all'inizio della **Phase 3** della skill `import-page`. Output finale: una di
queste etichette → `pagefly` | `gempages` | `replo` | `shopify_native` | `funnelish` | `heyflow` | `unknown`.

## Strategia generale

La detezione avviene in **due livelli**, in quest'ordine:

1. **Theme inventory check (fast-path candidate, correttivo #2)** — chiama
   `mcp__working_suite_shopify_admin__detect_page_builder` PRIMA di fare il
   fetch dell'HTML. Se lo store ha già file Liquid emessi da PageFly/GemPages/
   Replo sul suo tema, NON serve scaricare l'HTML pubblico — possiamo leggere
   il Liquid esistente direttamente. Vedi §"Fast-path branch" sotto.

2. **HTML signal scan (fallback / non-Shopify builder)** — se il fast-path
   non si applica (o non è raccomandato), scarica l'HTML e cerca segnali in
   3 luoghi:
   - `<meta name="generator">` (più affidabile, raro)
   - Script `src=...` (molto affidabile per tool esterni)
   - CSS class patterns sul `<body>` o sui top-level container

Non chiedere all'operatore di confermare — la detezione è solo info utile per
adattare l'analisi nelle phase successive, non un blocker.

## Fast-path branch (correttivo #2)

**Quando**: all'inizio di Phase 3, prima di fare qualsiasi WebFetch o curl.

**Come**:
1. Chiama `mcp__working_suite_shopify_admin__detect_page_builder` con:
   ```
   store_id:              <dal contesto>
   theme_id:              <dal contesto della sessione di import — risolto via check-connection in Phase 2>
   confidence_threshold:  0.7
   ```
2. Leggi la risposta:
   ```json
   {
     "platform": "pagefly" | "gempages" | "replo" | "shopify_native" | "unknown",
     "confidence": 0.85,
     "fast_path_recommended": true,
     "matched_files": ["sections/pf-hero-01.liquid", ...],
     "per_platform_counts": { "pagefly": 3, "gempages": 0, "replo": 0 },
     "total_assets": 87
   }
   ```
3. **Se `fast_path_recommended === true`**:
   - Comunica all'operatore: "Detect: **{platform}** sul tema esistente
     ({matched_files.length} file). Salto il fetch dell'URL e leggo il Liquid
     direttamente dal tema."
   - Skip Phase 2 (l'HTML pubblico non serve — abbiamo già la fonte canonica).
   - In Phase 4 (section detection) usa `matched_files` come confine delle
     sezioni: ogni file `sections/<prefix>-NN-*.liquid` è una sezione candidata.
     Non c'è bisogno di splitting visivo — il page builder ha già fatto il
     boundary work al momento di scrivere quei file.
   - **Vai a Phase 4**.
4. **Se `fast_path_recommended === false`**:
   - Comunica all'operatore: "Detect dal tema: {platform} (confidence
     {confidence}). Procedo con il fetch dell'URL pubblico."
   - Prosegui normalmente con Phase 2 → Phase 3 HTML scan.

**Quando NON usare fast-path nemmeno se raccomandato**:
- L'operatore ha esplicitamente messo `source_kind === "html_paste"` o
  `source_kind === "builder_export"` — sta dicendo "voglio importare
  QUESTA versione specifica", non quella sul tema attuale. Honor the input.
- L'URL sorgente è di un dominio **diverso** dallo store di destinazione
  (es. sta importando una pagina del competitor): il tema dello store ha
  Liquid SUO, non quello del sorgente. Non c'è correlazione, skip
  fast-path.

## Pattern per piattaforma

## Pattern per piattaforma

### PageFly

Segnali:
- Script src contiene `pagefly-build.com` / `cdn.pagefly.io` / `pagefly.app`
- CSS class prefisso `pf-` sui container (es. `pf-23-section`, `pf-row`)
- Inline marker: `<div data-pf-type="...">` o `data-pf-id="..."`
- Liquid markers nel sorgente theme: `{% section 'pagefly-...' %}`

Sotto-tipi:
- PageFly v3 (legacy): più markup inline, classi tipo `pf-1`-`pf-99`
- PageFly v4+ (attuale): markup più semantico, classi tipo `pf-section-X`

Per la skill v1 non distinguiamo le sub-versioni — `pagefly` come unico label.

### GemPages

Segnali:
- Script src contiene `gempages.app` / `cdn.gempages.com`
- CSS class prefisso `gp-` (es. `gp-component`, `gp-row`)
- `data-gp-component` su elementi top-level

### Replo

Segnali:
- Script src contiene `replo.app` / `cdn.replo.app`
- CSS class prefisso `replo-` (es. `replo-section-X`)
- File Liquid sul tema con prefix `sections/replo-*.liquid` (preferito dal
  fast-path branch sopra)

### Shopify nativo (theme default come Dawn, Impulse, Sense, ecc.)

Segnali:
- Niente script tool-esterno
- CSS class pattern `shopify-section` sui container generati dal template JSON
- `<meta name="shopify-checkout-api-token" content="...">`
- `<meta name="shopify-digital-wallet" ...>`
- Liquid section ids visibili: `section.<id>`, `template-product`, `template-page`

### Funnelish

Segnali:
- Script src contiene `funnelish.com` / `cdn.funnelish.io`
- Hostname della source URL = `*.funnelish.io` o dominio custom puntato Funnelish
- CSS class pattern `fnl-*`
- `<meta name="funnel-id" content="...">`

### HeyFlow

Segnali:
- Script src contiene `heyflow.app` / `cdn.heyflow.com`
- Class pattern `hf-*`
- `<meta name="generator" content="HeyFlow">`

### Unknown / fallback

Se nessuno dei pattern matcha, usa `unknown`. La skill prosegue con l'analisi
semantica generica (Phase 4) che funziona su qualsiasi HTML ben formato.

## Implementation hint per Claude

Pseudocode (Claude esegue tutto questo come logica interna, NON serve scrivere
code reale — è descrittivo):

```
function detectPlatform(html):
  if html contains "<meta name=\"generator\" content=\"" → extract value
    if value matches "PageFly|GemPages|Funnelish|HeyFlow|Shopify" → return that
  
  if html contains "pagefly-build.com" or "cdn.pagefly.io" → return "pagefly"
  if html contains "gempages.app" or "cdn.gempages.com" → return "gempages"
  if html contains "funnelish.com" or "cdn.funnelish.io" → return "funnelish"
  if html contains "heyflow.app" or "cdn.heyflow.com" → return "heyflow"
  if html contains "shopify-checkout-api-token" → return "shopify_native"
  
  return "unknown"
```

## Perché serve sapere la piattaforma?

Influenza scelte nella Phase 4 (section detection):
- **PageFly / GemPages**: il DOM è già diviso in "rows" / "sections" col tool's markup
  → usa quel markup come guida primaria per il splitting
- **Shopify nativo**: i `<section class="shopify-section" id="shopify-section-...">`
  sono i confini esatti delle sezioni nel template originale
  → 1 shopify-section = 1 sezione nostra
- **Funnelish / HeyFlow**: niente markup tool-specifico, il splitting è 100% semantico
  → leggi il DOM come fosse "qualsiasi pagina web", usa headings + landmark roles
- **Unknown**: stesso treatment di Funnelish/HeyFlow (semantic only)
