# CLAUDE.md — AutoMagisch Wonen

## Projectoverzicht

AutoMagisch Wonen is een statische blogsite voor Home Assistant-enthousiastelingen.
Blogs worden geschreven op basis van Home Assistant automations — elke post beschrijft
een automation, legt de logica uit en linkt naar de benodigde hardware via bol.com.

**Hosting:** Cloudflare Pages (statisch)
**Taal:** Nederlands — altijd `je`/`jouw`, nooit `u`/`uw`
**Design:** Obsidian dark theme (Space Grotesk + Outfit, emerald + steel blue)

## PUSH-REGELS

**NOOIT zelfstandig naar `main` pushen zonder expliciete goedkeuring.**

1. Werk lokaal, commit naar de juiste branch
2. Push naar `dev` mag na voltooien taak
3. Push naar `main` alleen na aparte expliciete instructie

## AI-CMS workflow

| Taak | Skill |
|---|---|
| Blog schrijven vanuit automation YAML | `_dev/CMS-BLOG.md` |

## Architectuur

```
public/
  index.html              ← Homepage (auto-renders via JS uit /blogs/index.json)
  blogs/
    index.html            ← Blog overzicht (auto-renders via JS)
    index.json            ← Blog-registry — altijd bijwerken na nieuw blog
    [slug]/index.html     ← Individuele blogposts

_dev/
  blog-template.html      ← Master template voor blogposts
  CMS-BLOG.md             ← CMS-instructies voor nieuwe blogs

_upload/                  ← Bronafbeeldingen — hier neerzettten vóór schrijven
```

## Content-registry schema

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

## Tech stack

- **Hosting:** Cloudflare Pages (statisch)
- **CSS/JS:** Tailwind CSS CDN (inline config) + vanilla JS
- **Fonts:** Google Fonts CDN (Space Grotesk, Outfit, JetBrains Mono, Material Symbols)
- **Afbeeldingen:** Zelf-gehost in `public/images/`

## Vaste stijlregels

- Geen em-dashes (—)
- Geen u/uw
- Geen externe afbeeldingsURLs
- Geen prijzen noemen
- Bol.com links altijd via partnerkoppeling + `rel="noopener sponsored"`
