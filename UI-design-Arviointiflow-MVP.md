# UI-design: Arviointiflow (MVP) + Väritys/typografia/spacing

Tämä sivu kuvaa arviointipolun minimiversion (MVP) käyttäjäkokemuksen, ruutukohtaiset vastuut ja keskeiset UI-periaatteet.

## Tavoite

- vastaaja pystyy arvioimaan kaikki näytteet ilman koulutusta
- virhetilanteet ovat selkeitä ja palautuminen helppoa
- flow toimii nopeasti mobiilissa (yksi käsi, lyhyet tekstit, isot painikkeet)

## MVP-flow (käyttäjäpolku)

```mermaid
flowchart LR
  A[Home] --> B[Study / Sample]
  B --> C[Evaluation]
  C --> D[Tallennus]
  D --> E{Lisaanayte?}
  E -- Kyllä --> B
  E -- Ei --> F[Taustatiedot + koonti]
```

| Vaihe | Käyttäjän tavoite | UI-signaali | Valmis kun |
|---|---|---|---|
| 1. Home | aloittaa arviointi | pää-call-to-action + aktiivinen kysely | käyttäjä painaa "Aloita arviointi" |
| 2. Study / Sample | tunnistaa näyte ja tehtävä | näytekoodi + eteneminen | käyttäjä siirtyy arviointiin |
| 3. Evaluation | antaa vastaukset | asteikko/monivalinta + pakolliset kentät | validit vastaukset syötetty |
| 4. Tallennus | varmistaa datan talteenotto | loading/disabled tila + palauteteksti | tallennus onnistuu |
| 5. Seuraava näyte tai valmis | jatkaa tai päättää kierros | automaattinen reititys seuraavaan vaiheeseen | kaikki näytteet käsitelty |
| 6. Taustatiedot + koonti | viimeistelee session | taustatietolomake + valmis-tila | koonti tallennettu |

## Ruutukohtaiset UI-vaatimukset

| Screen/tila | Must-have elementit | UX-check |
|---|---|---|
| Home | ensisijainen CTA "Aloita arviointi", toissijainen "Hallinnoi kyselyä", aktiivinen kyselyn nimi | päätoiminto löytyy alle 3 sekunnissa |
| Study / Evaluation | näytekoodi yläpään, eteneminen (esim. 2/5), pakolliset kysymykset selkeästi | "Seuraava" aktivoituu vain validilla syötteellä |
| Lataustila | yksinkertainen loading-indikaattori ja selite | käyttäjä ymmärtää että sovellus toimii |
| Virhetila | yksi selkeä virheviesti + "Yritä uudelleen" | ei teknistä debug-tekstiä käyttäjälle |

## Komponenttitaso (MVP)

- `ScreenContainer`: yhtenäinen marginaali, safe-area ja scroll-käyttö
- `Button`: ensisijainen/toissijainen nappivariantti
- kysymyskomponentit:
  - asteikkokysymys (0-10)
  - monivalinta (multiSelect)

## Design tokens: väritys / typografia / spacing

### Varipaletti (src/theme/colors.ts)

| Token | Hex | Näyte | Käyttö |
|---|---|---|---|
| `background` | `#FAF3E0` | ![](https://singlecolorimage.com/get/FAF3E0/24x24) | sivujen perustausta |
| `surface` | `#FFFFFF` | ![](https://singlecolorimage.com/get/FFFFFF/24x24) | kortit ja nostetut pinnat |
| `surfaceMuted` | `#F4EFE6` | ![](https://singlecolorimage.com/get/F4EFE6/24x24) | hillitty tausta (info-banneri) |
| `primary` | `#1C2520` | ![](https://singlecolorimage.com/get/1C2520/24x24) | ensisijainen CTA / korostus |
| `onPrimary` | `#FFFFFF` | ![](https://singlecolorimage.com/get/FFFFFF/24x24) | teksti primary-taustalla |
| `textPrimary` | `#1C2520` | ![](https://singlecolorimage.com/get/1C2520/24x24) | pääteksti |
| `textSecondary` | `#3A4540` | ![](https://singlecolorimage.com/get/3A4540/24x24) | toissijainen teksti |
| `textMuted` | `#6B7280` | ![](https://singlecolorimage.com/get/6B7280/24x24) | metadata / hillitty teksti |
| `border` | `#DED9CE` | ![](https://singlecolorimage.com/get/DED9CE/24x24) | reunaviivat |
| `success` | `#10B981` | ![](https://singlecolorimage.com/get/10B981/24x24) | onnistumistila |
| `error` | `#EF4444` | ![](https://singlecolorimage.com/get/EF4444/24x24) | virhetila |

### Typografia (src/theme/typography.ts)

| Token | Asetukset | Preview (suuntaa antava) | Tyypillinen käyttö |
|---|---|---|---|
| `title` | 28/34, 700, ls -0.5 | # Näyteotsikko / Sample Title | päänäkymä, hero-otsikot |
| `h2` | 18/24, 700 | ## Väliotsikko / Section Heading | osio-otsikot |
| `body` | 16/24, 500 | Tavallinen leipäteksti mobiilinäkymään. | selitteet, sisältöteksti |
| `caption` | 13/18, 600 | Pieni metadata-teksti | apu- ja metatieto |
| `button` | 17/22, 700, ls 0.5 | **ALOITA ARVIOINTI** | CTA-tekstit |

> Huom: GitHub Wiki ei renderöi tarkkaa fonttiperhettä tai pixel-perfect kokoa kuten sovellus, joten preview on visuaalinen suunta.

### Spacing-scale (src/theme/spacing.ts)

| Token | Px | Visualisoitu mitta (suhteellinen) | Käyttö |
|---|---:|---|---|
| `xs` | 4 | `▮` | tiheimmät välit, icon + label |
| `sm` | 8 | `▮▮` | pienet valit, rivit |
| `md` | 16 | `▮▮▮▮` | perusvälit |
| `lg` | 24 | `▮▮▮▮▮▮` | kortin sisäiset välit |
| `xl` | 32 | `▮▮▮▮▮▮▮▮` | osioiden välinen rytmi |

8px-grid-ajattelu: `sm=1x`, `md=2x`, `lg=3x`, `xl=4x`.

### Käyttö-ohjeet (MVP)

| Teema | Do | Don’t |
|---|---|---|
| CTA-värit | Käytä `primary + onPrimary` ensisijaisissa nappuloissa | Älä käytä `background`-väriä pääpainikkeessa |
| Pinta- ja taustaväri | Käytä `surface` korteille, `background` ruudun rungolle | Älä sekoita satunnaisia uusia harmaita ilman tokenia |
| Spacing-rytmi | Käytä 8px-gridiä (`sm`, `md`, `lg`, `xl`) | Älä käytä irrallisia arvoja kuten 10, 14 tai 22 ilman syytä |
| Typografiahierarkia | `title/h2` otsikoihin, `body` leipätekstiin, `caption` metadataan | Älä käytä samaa tyyliasteikkoa kaikille tekstielementeille |
| Tilavärit | Käytä `success` ja `error` vain tilaviestintään | Älä käytä statusvärejä brandikorostuksina |

#### Nopea tarkistuslista ennen mergeä

- [ ] Ensisijainen CTA on `primary`-taustalla ja teksti `onPrimary`.
- [ ] Kortit käyttävät `surface`-taustaa ja reunat tulevat tokenista `border`.
- [ ] Spacing noudattaa token-asteikkoa (`xs`...`xl`), ei ad hoc -px arvoja.
- [ ] Otsikko/leipäteksti/metatieto käyttävät oikeaa typografiatokenia.
- [ ] Virhe- ja onnistumistiloissa käytetään `error` / `success` johdonmukaisesti.

## UX-periaatteet

- **Yhden tehtävän ruutu:** jokainen ruutu ohjaa yhteen päätoimintoon
- **Selkeä eteneminen:** käyttäjä tietää aina missä kohtaa flowta on
- **Virheiden esto ensin:** estetään virheellinen lähetys UI-tasolla ennen palvelukerrosta
- **Nopea palautteenantaminen:** painalluksesta vastaus (disable/loading/success) heti

## Ei-MVP (myohemmin)

- luonnostallennus kesken flow:n
- saavutettavuuslaajennukset (esim. suuret fonttikoot + ruudunlukijapolkujen hienosäätö)
- visuaalinen tulosnäkymä vastaajalle
- monikielinen UI kaikissa arviointivaiheissa

