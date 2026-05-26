# Liquidify rules — HTML chunk → Liquid + schema

Leggi all'inizio della **Phase 5** della skill `import-page`. Spiega come
trasformare un `html_chunk` (estratto in Phase 4) in un file Liquid valido
con `{% schema %}` block, rispettando la **Editability Hard Rule**.

## Editability Hard Rule (riassunto)

Ogni testo, immagine, link, colore visibile nella sezione DEVE essere un
`setting` (top-level o block) del `{% schema %}`. **No testi hardcoded nel
markup.** Pieno riferimento in
`../create-new-pdp/references/section-schema-patterns.md`.

## Strategie

Hai 2 modi per generare il Liquid:

### Modo A — Sezione library match (preferito)

Se in Phase 4 la sezione aveva `suggested_library_slug !== null` E quella
sezione esiste nel workspace (verifica via
`mcp__working_suite__list_section_definitions`), allora:

1. Recupera il `liquid_source` della library section (es. `hero-basic@1.0.0`)
2. NON modificare il markup
3. Nel `{% schema %}` block, sostituisci i `default` dei settings whose `id`
   matcha le chiavi di `extracted_fields`
4. Push del file finale sul tema

**Esempio**: library `hero-basic` ha:
```liquid
{% schema %}
{"settings":[{"type":"text","id":"headline","default":"Compra ora"}]}
{% endschema %}
```
Se `extracted_fields.headline === "Addio occhiaie"`, sostituisci → `"default":"Addio occhiaie"`.

Vantaggi: la sezione è già A/B-testable, ha già il tracking analytics standard,
e l'operatore può ulteriormente editarla nel composer.

### Modo B — Custom workspace section (fallback)

Se non c'è library match, genera Liquid da zero a partire dall'HTML chunk.
Algoritmo (descrittivo, Claude lo applica come logica interna):

1. **Wrapper**: avvolgi il chunk in:
   ```liquid
   <section class="ws-import-{kind}-{short_hash}" data-ws-section="import-{kind}" data-ws-version="1.0.0">
     ...
   </section>
   ```
   dove `{short_hash}` = primi 8 char di `sha256(html_chunk)` per evitare collision di class name.

2. **Sostituzione field**: per ogni `extracted_fields[X]`, trova nel chunk il
   nodo corrispondente e sostituisci con `{{ section.settings.X | escape }}` (per
   tag testuali) o `{{ section.settings.X }}` (per richtext/html).
   - Immagini: `<img src="...">` → `<img src="{{ section.settings.X | image_url: width: 1600 }}">`
   - Link: `<a href="...">` → `<a href="{{ section.settings.X }}">`
   - Color inline: `style="background: #123456"` → `style="background: {{ section.settings.X }}"`

3. **Schema block**: alla fine del file, aggiungi un `{% schema %}` block:
   ```liquid
   {% schema %}
   {
     "name": "Import — {kind} ({title_for_human})",
     "tag": "section",
     "class": "ws-section ws-import-{kind}",
     "settings": [
       { "type": "<derived>", "id": "<from extracted_fields key>", "label": "<human label>", "default": "<extracted value>" }
       ...
     ]
   }
   {% endschema %}
   ```

4. **Derivazione setting type** (regole):
   - Field key contiene `image` o value è URL CDN immagine → `image_picker`
   - Field key contiene `url` o value matcha `^https?://` → `url`
   - Field key contiene `color` o value matcha `^#[0-9a-f]{3,6}$` → `color`
   - Field value lungo (> 200 char) o contiene `<br>` o tag HTML → `richtext`
   - Field value lungo (50-200 char) senza HTML → `textarea`
   - Field value corto < 50 char → `text`

5. **CTA tracking** (se la sezione ha CTA) — vedi §"Analytics injection template" sotto. **Obbligatorio** su ogni sezione con CTA, anche se è la CTA consolidata di Phase 4.5.

## Analytics injection template (correttivo #6)

**Hard rule**: ogni sezione che genera (sia Modo A library-based che Modo B
custom) DEVE includere, prima del `{% schema %}` block, lo snippet analytics
sotto. Senza questo snippet la dashboard `/app/<ws>/analytics` non riceve gli
eventi `cta_click` e l'attribuzione delle conversioni della pagina importata
risulta vuota.

Il pattern canonico è in `../create-new-pdp/references/analytics-instrumentation.md`;
qui sotto la versione **import-specific** (con `cta_id` auto-derivato dal kind
+ posizione, in modo che re-import ripetuti producano lo stesso id stabile).

### Snippet da emettere

In coda al markup, **prima** del `{% schema %}` block:

```liquid
{%- comment -%}
  Working Suite Analytics — auto-injected by import-page skill (correttivo #6).
  Emits cta_click events for every element with data-wsa-cta-id.
  The SDK (window.wsa) is auto-installed on stores registered in
  analytics_sources — no separate install step.
{%- endcomment -%}
<script>
  (function() {
    if (!window.wsa) return;
    var root = document.currentScript && document.currentScript.parentElement;
    if (!root) return;
    root.querySelectorAll('[data-wsa-cta-id]').forEach(function(el) {
      el.addEventListener('click', function(e) {
        var t = e.currentTarget;
        window.wsa.track('cta_click', {
          props: {
            cta_id:       t.dataset.wsaCtaId,
            cta_label:    (t.textContent || '').trim().slice(0, 200),
            cta_position: t.dataset.wsaCtaPosition || null,
            section_id:   {{ section.id | json }},
            template:     {{ template.suffix | default: template.name | json }}
          }
        });
      });
    });
  })();
</script>
```

### Settings obbligatori da aggiungere allo `{% schema %}`

Per ogni CTA della sezione, lo schema deve esporre QUATTRO settings (perché
l'operatore possa modificarli dal theme editor senza editare Liquid):

```json
{ "type": "url",  "id": "cta_url",      "label": "Destinazione CTA",          "default": "<extracted o consolidated>" },
{ "type": "text", "id": "cta_label",    "label": "Testo bottone CTA",          "default": "<extracted o consolidated>" },
{ "type": "text", "id": "cta_id",       "label": "ID stabile (analytics)",     "default": "import-<kind>-<position>" },
{ "type": "text", "id": "cta_position", "label": "Macro-zona (hero/mid/closing)", "default": "<derivato dalla position>" }
```

`cta_id` default rules (per assicurare stabilità su re-import):
- Pagina con UNA CTA finale (post Phase 4.5 consolidation): `import-closing-buy`
- Pagina con più sezioni che hanno CTA (raro, solo se l'operatore ha rifiutato
  la consolidazione): `import-<kind>-<position>-<short_hash>` dove
  `short_hash` = primi 4 char di `sha256(cta_url + cta_label)`.

`cta_position` default rules:
- Sezione index 0-1 della pagina → `"hero"`
- Sezione nell'ultimo terzo della pagina → `"closing"`
- Tutto il resto → `"mid"`

### Markup CTA (esempio completo)

```liquid
<a
  class="ws-import-cta ws-import-{{ section.settings.cta_position }}"
  href="{{ section.settings.cta_url }}"
  data-wsa-cta-id="{{ section.settings.cta_id | escape }}"
  data-wsa-cta-position="{{ section.settings.cta_position | escape }}"
>
  {{ section.settings.cta_label | escape }}
</a>

{%- comment -%} ... analytics snippet sopra ... {%- endcomment -%}

{% schema %}
  {
    "name": "Import — {kind}",
    "settings": [
      { "type": "url",  "id": "cta_url",      "label": "Destinazione CTA",          "default": "{chosen_url}" },
      { "type": "text", "id": "cta_label",    "label": "Testo bottone CTA",         "default": "{primary_label}" },
      { "type": "text", "id": "cta_id",       "label": "ID stabile (analytics)",    "default": "import-closing-buy" },
      { "type": "text", "id": "cta_position", "label": "Macro-zona",                "default": "closing" }
      // + altri settings derivati da extracted_fields ...
    ]
  }
{% endschema %}
```

### Cosa NON emettere

- Eventi diversi da `cta_click` — `page_view`, `scroll_depth`, `add_to_cart`,
  `begin_checkout`, `purchase`, `funnel_abandon` sono **auto-gestiti** dal SDK
  installato sul tema. Non duplicarli da Liquid.
- `step_*` eventi — sono SOLO per la skill quiz. Le pagine importate via
  import-page non sono quiz (per scope v1).
- Tracking pixel di terze parti (FB pixel, GA4, ecc.) — il SDK Working Suite
  ha già il routing; non serve injection diretta in Liquid.

### Verifica post-push (Phase 6)

Quando una sezione è pushata, l'operatore può aprire la pagina sul tema in
preview e con DevTools → Network filtrare per `ingest`. Clic su una CTA →
deve apparire una request POST a `/api/webhooks/ingest` con
`{ "event":"cta_click", "props":{"cta_id":"import-closing-buy", ...} }`.

Se non appare, debug:
1. `window.wsa` esiste? (se no, lo store non ha analytics_source registrata —
   stop, va configurato prima dell'import)
2. L'elemento ha `data-wsa-cta-id` non vuoto?
3. Lo `<script>` è dentro la sezione (non duplicato fuori)?

## Blocks (per sezioni ripetibili)

Se il `kind` è `usp_grid`, `faq`, `reviews`, `testimonials`, `features_list`,
`comparison_table`, le sotto-unità (colonne, FAQ, recensioni) devono diventare
`blocks` nello schema, non settings top-level.

Esempio per `usp_grid` con 3 colonne identificate in Phase 4:
```liquid
{% for block in section.blocks %}
  <article {{ block.shopify_attributes }}>
    <img src="{{ block.settings.icon | image_url: width: 128 }}" alt="">
    <h3>{{ block.settings.title | escape }}</h3>
    <p>{{ block.settings.description | escape }}</p>
  </article>
{% endfor %}

{% schema %}
{
  "name": "Import — USP Grid",
  "blocks": [{
    "type": "usp",
    "name": "USP",
    "settings": [
      {"type":"image_picker","id":"icon","label":"Icona"},
      {"type":"text","id":"title","label":"Titolo"},
      {"type":"textarea","id":"description","label":"Descrizione"}
    ]
  }],
  "presets": [{
    "name": "Import — USP Grid",
    "blocks": [
      {"type":"usp","settings":{"title":"<extracted col 1 title>","description":"<extracted col 1 desc>"}},
      {"type":"usp","settings":{"title":"<extracted col 2 title>","description":"<extracted col 2 desc>"}},
      ...
    ]
  }]
}
{% endschema %}
```

I `blocks` nel preset popolano la sezione con i dati estratti al primo render —
poi l'operatore può aggiungere/rimuovere/modificare dall'editor Shopify o dal
composer Working Suite.

## App blocks (Katching, ReCharge, Judge.me) — manuali in v1

NON aggiungere `@app` blocks automaticamente in questa skill v1. La detezione
avverrà in v2. Per ora la skill non rileva e non riproduce app blocks — segnala
solo nel riepilogo Phase 6 che ci sono potenzialmente app blocks da
reinstallare manualmente.

## Validazione finale

Prima del push (Phase 5.3), valida che il Liquid generato:
1. Ha il blocco `{% schema %}` ben formato (JSON.parse non lancia)
2. Ogni `setting.id` referenziato nel markup esiste nello schema
3. Niente testi hardcoded fuori dai default settings/blocks
4. Niente classi CSS che collidono con il tema esistente (usa sempre prefisso
   `ws-import-` o `ws-section-`)

Se la validazione fallisce, segnala in Phase 6 e proponi all'operatore di
escludere quella sezione (puoi mettere uno spazio vuoto come placeholder).
