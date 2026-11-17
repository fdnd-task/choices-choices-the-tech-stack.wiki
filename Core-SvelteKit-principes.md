# Choices, Choices - The Tech-stack

# SvelteKit Core Principles

## Performance meten en de juiste renderstrategie kiezen

### Doel van deze workshop

In de vorige workshop heb je 11ty geïnstalleerd en een aanpak bedacht om frameworks te vergelijken. In deze vervolgworkshop onderzoek je hoe de 11ty- en SvelteKit-versies van jullie project presteren én welke renderstrategie past bij de verschillende pagina’s van je project.

Aan het einde kun je:

- een eerlijke, reproduceerbare vergelijking opzetten tussen de 11ty- en SvelteKit-app;
- Speedlify-resultaten lezen zonder één score als volledige waarheid te behandelen;
- per pagina onderbouwen of SSG, SSR of CSR passend is;
- je bevindingen vastleggen en vertalen naar concrete verbeteringen.

## Voorbereiding

Zorg dat je voordat je begint het volgende hebt:

- een 11ty-versie en een SvelteKit-versie van vergelijkbare onderdelen van je project;
- beide versies online op een publiek bereikbare URL, zodat Speedlify ze kan testen;
- dezelfde of zo vergelijkbaar mogelijke content, afbeeldingen en functionaliteit;
- een issue of document waarin je je testaanpak en bevindingen bijhoudt.

> Lukt het niet om beide apps online te zetten? Bespreek met je docent een alternatief. Een vergelijking met verschillende testomstandigheden is niet heel nuttig.


## 1. Een nuttige vergelijking opzetten

Een meetresultaat zegt pas iets als duidelijk is **wat** je hebt getest en **onder welke omstandigheden**. Een framework is niet automatisch sneller of beter op basis van één Lighthouse-score.

### 🛠️ Opdracht 1 — Maak je testplan (10 min)

Bespreek met je team en leg vast in een issue:

1. Welke pagina’s testen jullie in beide apps? Kies bijvoorbeeld een overzichtspagina en een detailpagina.
2. Zijn content, afbeeldingen, fonts en functionaliteit voldoende vergelijkbaar?
3. Zijn beide apps getest op een vergelijkbare hostingomgeving?
4. Hoe leggen jullie verschillen en mogelijke verklaringen vast?

> **ProTip:** Noteer vooraf wat gelijk moet zijn en wat onvermijdelijk verschilt. Zo voorkom je dat je achteraf alleen de uitkomst verklaart die je verwachtte.

---

## 2. Meten met Speedlify

Speedlify automatiseert Lighthouse-metingen voor websites en kan resultaten bewaren, zodat je ze over tijd kunt vergelijken. De precieze inrichting hangt af van de omgeving die jullie gebruiken; volg daarvoor de actuele documentatie.

### 🛠️ Opdracht 2 — Test beide apps (35 min)

1. Voeg de gekozen 11ty- en SvelteKit-URL’s toe aan jullie Speedlify-testopzet.
2. Laat voor beide versies dezelfde pagina’s meten.
3. Verzamel de resultaten voor onder andere:
   - Performance;
   - Accessibility;
   - Best Practices;
   - SEO;
   - relevante Lighthouse-metrics, zoals Largest Contentful Paint (LCP), Cumulative Layout Shift (CLS) en Total Blocking Time (TBT), als die in de rapportage beschikbaar zijn.
4. Herhaal de meting of verzamel meerdere meetmomenten als dat binnen jullie opzet kan.
5. Noteer naast de cijfers ook de omstandigheden: datum, URL, hosting en opvallende verschillen in de implementatie.

### Leg de resultaten vast

| Pagina | Framework | Performance | Accessibility | Best Practices | SEO | Opvallende metric of bevinding |
|---|---|---:|---:|---:|---:|---|
| Overzicht | 11ty |  |  |  |  |  |
| Overzicht | SvelteKit |  |  |  |  |  |
| Detail | 11ty |  |  |  |  |  |
| Detail | SvelteKit |  |  |  |  |  |

### 🛠️ Opdracht 3 — Interpreteer de uitkomst (25 min)

Beantwoord met je team:

1. Welke verschillen vallen op? Zijn ze consistent over de gekozen pagina’s?
2. Welke verschillen kunnen door het framework komen, en welke mogelijk door implementatie, assets, hosting of configuratie?
3. Welke bevindingen uit Lighthouse geven concrete aanknopingspunten voor verbetering?
4. Wat kun je op basis van deze test **niet** concluderen?
5. Welke extra test zou helpen om een opvallende uitkomst te onderzoeken?

> **Let op:** Lighthouse is een geautomatiseerde test onder specifieke omstandigheden. Een score is geen volledige meting van echte gebruikerservaring, toegankelijkheid of kwaliteit. Gebruik scores als aanwijzing; bekijk ook de onderliggende audits en test de website zelf handmatig.

---

## 3. SSG, SSR en CSR in SvelteKit

De renderstrategie bepaalt waar en wanneer HTML voor een pagina wordt gemaakt. In SvelteKit kunnen pagina’s verschillende strategieën gebruiken. De keuze hangt af van de inhoud en het moment waarop die beschikbaar moet zijn — niet alleen van de vraag of een pagina interactief is.

| Strategie | Wanneer wordt de HTML gemaakt? | Past vaak bij | Aandachtspunt |
|---|---|---|---|
| **SSG** — Static Site Generation / prerendering | Tijdens de build | Informatiepagina’s, vaste content en pagina’s waarvan de routes en gegevens bij de build bekend zijn | Nieuwe content verschijnt doorgaans pas na een nieuwe build |
| **SSR** — Server-Side Rendering | Bij een verzoek van een bezoeker | Pagina’s met actuele serverdata, verzoekafhankelijke inhoud of dynamische routes die niet vooraf te genereren zijn | Vereist een passende server- of adapterconfiguratie; denk aan caching en serverbelasting |
| **CSR** — Client-Side Rendering | In de browser, met JavaScript | Onderdelen die sterk afhangen van browserinteractie of client-only APIs | HTML kan aanvankelijk beperkt zijn; let op toegankelijkheid, laadtijd en zoekmachine-indexering |

### Belangrijke nuance

- Een **dynamische route** is niet automatisch SSR. Een route zoals `/artikelen/[slug]` kan worden geprerenderd als de mogelijke slugs en benodigde data tijdens de build bekend zijn.
- Een pagina met interactie hoeft niet volledig CSR te zijn. Je kunt de pagina server-side of statisch renderen en daarna interactieve onderdelen hydrateren.
- SvelteKit rendert standaard aan de serverkant en hydrateert de pagina in de browser. Met route-opties kun je onder meer prerendering en SSR aanpassen. Controleer de actuele SvelteKit-documentatie voor de juiste instellingen.
- Kies CSR niet alleen omdat gegevens “dynamisch” zijn. Vraag ook: wanneer verandert de data, voor wie verschilt die, en wanneer moet de bezoeker die zien?

---

## 4. Breng de pagina’s van je project in kaart

### 🛠️ Opdracht 4 — Maak een pagina-inventaris (35 min)

Bekijk de routes en pagina’s van jullie project. Denk aan overzichts-, detail-, zoek-, formulier- en accountpagina’s. Vul per pagina de tabel in.

| Pagina / route | Welke data staat erop? | Wanneer verandert die data? | Is de pagina per gebruiker anders? | Voorstel: SSG, SSR, CSR of combinatie | Waarom? |
|---|---|---|---|---|---|
| Bijvoorbeeld: `/over-ons` | Vaste projectinformatie | Zelden | Nee | SSG | Inhoud is bekend en verandert weinig |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |

Gebruik bij je afweging deze vragen:

1. Is de inhoud al bekend wanneer de app wordt gebouwd?
2. Moet de pagina direct actuele gegevens ophalen bij ieder bezoek?
3. Verschilt de inhoud per bezoeker, sessie of verzoek?
4. Kan de pagina als HTML beschikbaar zijn voordat JavaScript draait?
5. Welke delen hebben echt browserinteractie nodig?
6. Wat betekent de keuze voor performance, toegankelijkheid, SEO, hosting en onderhoud?

### 🛠️ Opdracht 5 — Onderbouw en bespreek (10 min)

Kies één pagina waarover jullie twijfelen. Presenteer:

- de route en de inhoud;
- jullie voorgestelde renderstrategie;
- minstens één alternatief;
- de afweging tussen actualiteit, gebruikerservaring, technische complexiteit en hosting;
- wat jullie nog moeten uitzoeken of testen.

---

## Huiswerk

Werk jullie pagina-inventaris bij en leg per route vast in een issue:

- de gekozen strategie en de reden;
- welke data de pagina nodig heeft en waar die vandaan komt;
- welke SvelteKit-routeopties of data-loading-aanpak je verder wilt onderzoeken;
- één verbeterpunt uit de Speedlify/Lighthouse-resultaten;
- hoe je wilt controleren of die verbetering effect heeft.


## Extra uitdagingen

- Test dezelfde pagina na een concrete performanceverbetering en vergelijk de resultaten.
- Onderzoek of een detailroute met bekende content vooraf geprerenderd kan worden.
- Vergelijk een pagina met JavaScript uit en aan: wat blijft bruikbaar en wat verandert?
- Controleer handmatig een Lighthouse-audit in plaats van alleen de totaalscore te noteren.
- Onderzoek welke testmethode aanvullend nuttig is voor jullie project, bijvoorbeeld een browsercheck met Playwright.

## Checkout

Doe een STARR-reflectie over je aanpak en bevindingen.

### ✒️ Leervragen

Zet je antwoorden in je learning journal:

1. Wat heb je geleerd van de vergelijking tussen de 11ty- en SvelteKit-versies? Welke beperkingen had je test?
2. Welke pagina’s van jullie project kunnen volgens jou worden geprerenderd, en waarom?
3. Welke pagina’s hebben SSR of client-side gedrag nodig? Welke data of interactie maakt dat nodig?
4. Wat is het verschil tussen een dynamische route en een pagina die per se dynamisch gerenderd moet worden?
5. Welke technische keuze wil je als volgende testen of verbeteren?

## Extra bronnen

- [Speedlify — GitHub](https://github.com/zachleat/speedlify)
- [SvelteKit — Page options](https://svelte.dev/docs/kit/page-options)
- [SvelteKit — Page data](https://svelte.dev/docs/kit/load)
- [SvelteKit — Adapters](https://svelte.dev/docs/kit/adapters)
- [Lighthouse — Overview](https://developer.chrome.com/docs/lighthouse/overview)
- [Playwright — Getting started](https://playwright.dev/docs/intro)