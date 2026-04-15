# AutoMagisch Wonen — CMS Blog

**Versie:** 1.0
**Gebruik voor:** nieuwe blogs schrijven vanuit Home Assistant automations

---

## Vaste regels (nooit overtreden)

| Regel | Waarde |
|---|---|
| Aanspreekvorm | `je` / `jouw` — nooit `u` / `uw` |
| Gedachtestreepje | Nooit `—` gebruiken. Gebruik een punt of dubbele punt. |
| Afbeeldingen | Alleen uit `public/images/` — nooit externe URLs |
| Prijzen noemen | Nooit — verouderen snel |
| Em-dashes | Verboden |
| Bol.com links | Altijd via partnerkoppeling, altijd controleren op leverbaar |
| Artikel zonder bol.com links | Mag, maar voorkeur gaat uit naar minimaal 1 hardwarelink |

---

## Content-registry

| Bestand | Bevat |
|---|---|
| `public/blogs/index.json` | Array van blog-objecten |

**Blog-object schema:**
```json
{
  "slug": "automation-slug",
  "title": "Volledige blogtitel",
  "category": "Automatisering",
  "level": "Starter",
  "date": "2026-04-14",
  "image": "/images/automation-slug.jpg",
  "description": "Korte samenvatting, max 2 zinnen.",
  "devices": ["vacuum", "presence_detection"]
}
```

Categorieen: `Automatisering` | `Hardware` | `Energie`
Niveaus: `Starter` | `Gemiddeld` | `Gevorderd`

---

## Stap 0 — Afbeelding

Zoek bronbestand in `_upload/`:
```bash
bash scripts/resize-image.sh _upload/[bronbestand] [slug]
```
Slaat op als `public/images/[slug].jpg` + `.webp`.
Geen bestand: gebruik een passend bestaand beeld als placeholder.

---

## Stap 1 — Automation analyseren

Lees de YAML en extraheer:
- **Wat doet de automation?** (gedrag in gewone taal)
- **Welke triggers?** (time_pattern, state, device, event...)
- **Welke condities?** (aanwezigheid, tijdvenster, input_boolean...)
- **Welke acties?** (vacuum start, notificatie, scene, script...)
- **Welke entiteiten?** (vacuum, binary_sensor, input_datetime...)
- **Welke fysieke producten** kunnen aan de entiteiten gekoppeld worden?

---

## Stap 2 — Niveau bepalen

| Niveau | Kenmerken |
|---|---|
| Starter | 1-3 condities, standaard entiteiten, geen Jinja2 templates |
| Gemiddeld | Jinja2 templates, 4-6 condities, of meerdere acties/branches |
| Gevorderd | Node-RED, AppDaemon, Bayesian sensoren, complexe state machines |

---

## Stap 3 — Hardware identificeren

Koppel entiteiten aan fysieke producten:
- `domain: vacuum` → robotstofzuiger
- `domain: light` → slimme lamp
- `domain: climate` → thermostaat
- `domain: cover` → rolluik / gordijn
- `binary_sensor.*_motion` → bewegingssensor
- `binary_sensor.anyone_home` → aanwezigheidsdetectie (telefoon / router)
- `notify.mobile_app_*` → smartphone

Doe een websearch per productcategorie voor de beste actuele modellen die HA ondersteunen.
Controleer altijd leverbaar op bol.com voordat je een knop toevoegt.

---

## Stap 4 — Schrijfstijl

Schrijf als een Home Assistant-enthousiasteling die zijn setup deelt.

**Zinslengtes afwisselen.** Soms twee woorden. Dan een langere zin. Dan kort.

**Invalshoeken:**
- Wat doet het huis als jij er niet bij bent?
- Wat gaat er mis als je dit niet instelt?
- Welk probleem loste deze automation op?

**Verboden woorden:**
bovendien, echter, tot slot, kortom, daarnaast, tevens, uiteraard, zeker weten,
het spreekt voor zich, laten we eens kijken, in dit artikel, het is belangrijk om,
zoals eerder vermeld, concluderend, samenvattend, optimaal, naadloos, revolutionair,
innovatief, state-of-the-art

---

## Stap 5 — Artikelstructuur

```
H1: [Wat de automation doet]: [beknopte belofte]

Intro: 2-3 zinnen. Direct instappen.

Sidebar (automatisch in template):
  - Waarom het werkt (3 bullets)
  - Benodigde hardware (lijst met bol.com links)

H2: Hoe werkt de logica?
  Leg uit hoe triggers, condities en acties samenwerken.

YAML code block:
  De volledige automation YAML. Gebruik syntax highlighting klassen.

H2: Zo zet je het op
  3-5 genummerde stappen. Concrete entiteitnamen als voorbeeld.

H2: Tips en variaties
  2-3 uitbreidingsideeën.

FAQ (minimaal 4 vragen, vraaggestuurd)
```

**Minimale woordtelling:** 1.000 woorden
**SEO:** definitie in de eerste 60 woorden, vraaggestuurde H2's

---

## Stap 6 — Bol.com partnerlinks

```
https://partner.bol.com/click/click?p=2&t=url&s=[PARTNER_ID]&f=TXL&url=[ENCODED_BOL_URL]&name=[NAAM]&subid=blog_click
```

- Partnerlink: `rel="noopener sponsored"`
- Gewone link: `rel="noopener"`
- Niet leverbaar: geen knop, aanbeveling mag blijven

---

## Stap 7 — Template invullen

Kopieer `_dev/blog-template.html` naar `public/blogs/[slug]/index.html`.

| Placeholder | Waarde |
|---|---|
| `[TITLE]` | `[Artikeltitel] \| AutoMagisch Wonen` |
| `[META_DESC]` | 140-160 tekens, hoofdzoekwoord erin |
| `[CANONICAL]` | `https://automagischwonen.nl/blogs/[slug]/` |
| `[OG_IMAGE]` | `https://automagischwonen.nl/images/[slug].jpg` |
| `[ARTICLE_TITLE]` | De H1 |
| `[LEVEL]` | `Starter` / `Gemiddeld` / `Gevorderd` |
| `[CATEGORY]` | `Automatisering` / `Hardware` / `Energie` |
| `[DATE_ISO]` | `JJJJ-MM-DD` |
| `[DATE_DISPLAY]` | `D maand JJJJ` |
| `[IMG_SRC]` | `/images/[slug].jpg` |
| `[IMG_ALT]` | Beschrijvende alt-tekst |
| `[RELATED_SLUG_1/2]` | Slug uit index.json |
| `[RELATED_TITLE_1/2]` | Titel exact uit index.json |
| `[RELATED_DESC_1/2]` | description exact uit index.json |
| `[RELATED_LEVEL_1/2]` | level uit index.json |

**YAML code block:**
Vervang de voorbeeldregels door de echte automation.
Gebruik HTML-spans voor syntax highlighting:
- `<span class="yaml-key">sleutel:</span>` voor YAML-sleutels
- `<span class="yaml-str">waarde</span>` voor strings
- `<span class="yaml-val">entiteit</span>` voor entiteitnamen/diensten

---

## Stap 8 — Bestanden bijwerken

1. **`public/blogs/[slug]/index.html`** — ingevulde template
2. **`public/blogs/index.json`** — nieuw object bovenaan de array
3. **`public/sitemap.xml`** — voeg `<url>` toe (priority 0.7, changefreq monthly)

`public/index.html` en `public/blogs/index.html` NIET aanraken — renderen automatisch via JS.

---

## Kwaliteitscheck (altijd vóór push)

```
□ Geen u/uw in de tekst
□ Geen em-dashes (—)
□ Geen verboden woorden
□ Geen externe afbeeldingsURLs
□ Alle [PLACEHOLDERS] vervangen
□ og:image is absoluut URL
□ Meta description 140-160 tekens
□ public/blogs/index.json bijgewerkt (nieuwste bovenaan)
□ BreadcrumbList JSON-LD aanwezig
□ BlogPosting JSON-LD aanwezig
□ FAQPage JSON-LD aanwezig als FAQ-sectie aanwezig
□ Bol.com links hebben rel="noopener sponsored"
□ YAML syntax highlighting aanwezig
```

---

## Git & deployment

- Nooit pushen zonder expliciete goedkeuring
- Altijd eerst `dev`, daarna `main` na aparte bevestiging
