# Qvantum Content Kalender

## Wat dit project is
Een interactief content planning dashboard voor Qvantum's marketing team. Het is een single-file HTML applicatie (`Qvantum_Content_Kalender_v1.html`) die de volledige contentplanning beheert: social media posts, campagnes, deadlines en publicatieschema's.

## Tech stack
- **Type:** Single-file HTML/CSS/JavaScript applicatie (143 KB)
- **Framework:** Vanilla JS (geen build tools, geen npm)
- **Styling:** Inline CSS, Qvantum brand kleuren
- **Data:** Embedded in HTML of via localStorage
- **Geen server nodig** — opent direct in de browser

## Architectuur
```
qvantum-content-kalender/
├── .claude/                           ← Claude Code configuratie
├── Qvantum_Content_Kalender_v1.html   ← De volledige applicatie
└── .gitignore
```

Dit is bewust een single-file app. Alle logica, styling en data zitten in één HTML bestand. Dit maakt het eenvoudig te delen, te openen en te gebruiken zonder installatie.

## Scope-grenzen — KRITISCH
- Werk UITSLUITEND in `dashboards/qvantum-content-kalender/`
- Het `linkedin-dashboard` is een APART Node.js project — raak het NIET aan
- Wijzig NOOIT bestanden buiten deze map
- Als functionaliteit overlapt met het LinkedIn dashboard: vraag eerst of het hier of daar thuishoort

## Qvantum brand toepassing
Sinds 10 dec 2026 volgt de kalender de stijl van de nieuwe HQ-website. Het blok "HQ-WEBSITESTIJL" staat onderaan de `<style>` en overschrijft de oude bruine stijl via de `:root`-variabelen. Pas dat blok aan, niet de oude regels erboven. Bron van de tokens: `werkmap/outputs/huisstijllaag-hq/laag/theme/qvantum-nl/css/qv-tokens.css`.
- **Kleuren:**
  - inkt #0A0A0A en donker #232222;
  - papier #F4F3F0, podium #E9E7E2 en #DFDCD6;
  - grijs #5E5C58;
  - lijnen rgba(10,10,10,.14).
- **Accent:** oranje #FF8D5A, altijd effen, met tekst #232222. Nooit doorschijnend.
- **Knoppen:**
  - pil (999px) met een rand van 1px inkt;
  - primair = inkt, bij hover oranje met tekst #232222;
  - `.btn-accent` = oranje.
- **Koppen en labels:**
  - koppen gewicht 400 met letterafstand -.03em;
  - labels zonder hoofdletters;
  - geen schaduwen, radius 8px (klein 6px).
- **Font:** Host Grotesk. **Geen italics.**
- **Laat de logokleuren ongemoeid** (#14110C, #C41230, #002656): dat is het echte logo.
- **Kleurstreep per type:** `TYPE_COLORS` in de JS; LinkedIn post en de fallback zijn #8C8A86.

## Content planning context
De kalender dekt de volgende contentkanalen voor Qvantum:
- LinkedIn (bedrijfspagina + persoonlijke accounts)
- Social media (overige kanalen)
- Nieuwsbrieven / email campagnes
- Blog / website content
- Campagne-gerelateerde content (beurzen, productlanceringen)

De bijbehorende `marketing/media en item planning.xlsx` bevat aanvullende planningsdata — raadpleeg dit bestand voor context wanneer je content items toevoegt of wijzigt.

## Doelgroep
- Primair: Viktor (brand manager) voor planning en overzicht
- Secundair: Qvantum marketing team voor uitvoering
- De kalender moet visueel helder zijn: maand/weekoverzicht, kleurcodering per kanaal, status per item

## Bij wijzigingen
1. Open het HTML bestand in de browser en test visueel
2. Check of alle interactieve elementen werken (filters, toevoegen, bewerken)
3. Controleer dat de styling Qvantum brand-compliant is
4. Bestandsgrootte in de gaten houden — bij >200 KB overwegen om data te externaliseren
5. Maak een v2 kopie als je grote wijzigingen maakt (behoud altijd een werkende versie)
