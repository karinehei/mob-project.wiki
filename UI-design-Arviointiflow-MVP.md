# UI-design: Arviointiflow (MVP) + Varitys/typografia/spacing

Tama sivu kuvaa arviointipolun minimiversion (MVP) kayttajakokemuksen, ruutukohtaiset vastuut ja keskeiset UI-periaatteet.

## Tavoite

- vastaaja pystyy arvioimaan kaikki naytteet ilman koulutusta
- virhetilanteet ovat selkeita ja palautuminen helppoa
- flow toimii nopeasti mobiilissa (yksi kasi, lyhyet tekstit, isot painikkeet)

## MVP-flow (kayttajapolku)

1. **Home**: kayttaja aloittaa arvioinnin.
2. **Study/Sample vaihe**: nayte ja kysymykset naytetaan yhdessa selkeassa nakymassa.
3. **Evaluation**: vastaukset annetaan (asteikko + mahdollinen monivalinta).
4. **Tallennus**: palvelukerros tallentaa yhden naytteen arvioinnin.
5. **Seuraava nayte tai valmis**: flow jatkuu seuraavaan naytteeseen, kunnes kaikki on arvioitu.
6. **Taustatiedot + koonti**: session lopussa tallennetaan kokonaisuus.

## Ruutukohtaiset UI-vaatimukset

### Home

- ensisijainen CTA: "Aloita arviointi"
- toissijainen CTA: "Hallinnoi kyselya" (admin-rooli)
- nayta aktiivinen kyselyn nimi, jos saatavilla

### Study / Evaluation

- naytekoodi selkeasti ylapaan (esim. "Nayte 451")
- etenemisindikaattori (esim. "2 / 5")
- yksi kysymysryhma kerrallaan, mutta kaikki olennaiset kontrollit samalla ruudulla
- painike "Seuraava" aktiivinen vasta kun pakolliset vastaukset annettu

### Virhe- ja lataustilat

- latauksessa nayta yksinkertainen loading-tila
- verkko/tallennusvirheessa nayta yksi selkea virheviesti + "Yrita uudelleen"
- valta teknista terminologiaa kayttajaviestissa

## Komponenttitaso (MVP)

- `ScreenContainer`: yhtenainen marginaali, safe-area ja scroll-kaytto
- `Button`: ensisijainen/toissijainen nappivariantti
- kysymyskomponentit:
  - asteikkokysymys (0-10)
  - monivalinta (multiSelect)

## Design tokens: varitys / typografia / spacing

### Varipaletti (src/theme/colors.ts)

| Token | Hex | Nayte | Kaytto |
|---|---|---|---|
| `background` | `#FAF3E0` | ![](https://singlecolorimage.com/get/FAF3E0/24x24) | sivujen perustausta |
| `surface` | `#FFFFFF` | ![](https://singlecolorimage.com/get/FFFFFF/24x24) | kortit ja nostetut pinnat |
| `surfaceMuted` | `#F4EFE6` | ![](https://singlecolorimage.com/get/F4EFE6/24x24) | hillitty tausta (info-banneri) |
| `primary` | `#1C2520` | ![](https://singlecolorimage.com/get/1C2520/24x24) | ensisijainen CTA / korostus |
| `onPrimary` | `#FFFFFF` | ![](https://singlecolorimage.com/get/FFFFFF/24x24) | teksti primary-taustalla |
| `textPrimary` | `#1C2520` | ![](https://singlecolorimage.com/get/1C2520/24x24) | paateksti |
| `textSecondary` | `#3A4540` | ![](https://singlecolorimage.com/get/3A4540/24x24) | toissijainen teksti |
| `textMuted` | `#6B7280` | ![](https://singlecolorimage.com/get/6B7280/24x24) | metadata / hillitty teksti |
| `border` | `#DED9CE` | ![](https://singlecolorimage.com/get/DED9CE/24x24) | reunaviivat |
| `success` | `#10B981` | ![](https://singlecolorimage.com/get/10B981/24x24) | onnistumistila |
| `error` | `#EF4444` | ![](https://singlecolorimage.com/get/EF4444/24x24) | virhetila |

### Typografia (src/theme/typography.ts)

| Token | Asetukset | Preview (suuntaa antava) | Tyypillinen kaytto |
|---|---|---|---|
| `title` | 28/34, 700, ls -0.5 | # Nayteotsikko / Sample Title | paanakyma, hero-otsikot |
| `h2` | 18/24, 700 | ## Valiotsikko / Section Heading | osio-otsikot |
| `body` | 16/24, 500 | Tavallinen leipateksti mobiilinakymaan. | selitteet, sisaltoteksti |
| `caption` | 13/18, 600 | Pieni metadata-teksti | apu- ja metatieto |
| `button` | 17/22, 700, ls 0.5 | **ALOITA ARVIOINTI** | CTA-tekstit |

> Huom: GitHub Wiki ei renderoi tarkkaa fonttiperhetta tai pixel-perfect kokoa kuten sovellus, joten preview on visuaalinen suunta.

### Spacing-scale (src/theme/spacing.ts)

| Token | Px | Visualisoitu mitta (suhteellinen) | Kaytto |
|---|---:|---|---|
| `xs` | 4 | `▮` | tiheimmat valit, icon + label |
| `sm` | 8 | `▮▮` | pienet valit, rivit |
| `md` | 16 | `▮▮▮▮` | perusvalit |
| `lg` | 24 | `▮▮▮▮▮▮` | kortin sisaiset valit |
| `xl` | 32 | `▮▮▮▮▮▮▮▮` | osioiden valinen rytmi |

8px-grid-ajattelu: `sm=1x`, `md=2x`, `lg=3x`, `xl=4x`.

### Kaytto-ohjeet (MVP)

| Teema | Do | Dont |
|---|---|---|
| CTA-varit | Kayta `primary + onPrimary` ensisijaisissa nappuloissa | Ala kayta `background`-varia paapainikkeessa |
| Pinta- ja taustavari | Kayta `surface` korteille, `background` ruudun rungolle | Ala sekoita satunnaisia uusia harmaita ilman tokenia |
| Spacing-rytmi | Kayta 8px-gridia (`sm`, `md`, `lg`, `xl`) | Ala kayta irrallisia arvoja kuten 10, 14 tai 22 ilman syyta |
| Typografiahierarkia | `title/h2` otsikoihin, `body` leipatekstiin, `caption` metadataan | Ala kayta samaa tyyliasteikkoa kaikille tekstielementeille |
| Tilavarit | Kayta `success` ja `error` vain tilaviestintaan | Ala kayta statusvareja brandikorostuksina |

#### Nopea tarkistuslista ennen mergea

- [ ] Ensisijainen CTA on `primary`-taustalla ja teksti `onPrimary`.
- [ ] Kortit kayttavat `surface`-taustaa ja reunat tulevat tokenista `border`.
- [ ] Spacing noudattaa token-asteikkoa (`xs`...`xl`), ei ad hoc -px arvoja.
- [ ] Otsikko/leipateksti/metatieto kayttavat oikeaa typografiatokenia.
- [ ] Virhe- ja onnistumistiloissa kaytetaan `error` / `success` johdonmukaisesti.

## UX-periaatteet

- **Yhden tehtavan ruutu:** jokainen ruutu ohjaa yhteen paatoimintoon
- **Selkea eteneminen:** kayttaja tietaa aina missa kohtaa flowta on
- **Virheiden esto ensin:** estetaan virheellinen lahetys UI-tasolla ennen palvelukerrosta
- **Nopea palautteenantaminen:** painalluksesta vastaus (disable/loading/success) heti

## Ei-MVP (myohemmin)

- luonnostallennus kesken flow:n
- saavutettavuuslaajennukset (esim. suuret fonttikoot + ruudunlukijapolkujen hienosaato)
- visuaalinen tulosnakyma vastaajalle
- monikielinen UI kaikissa arviointivaiheissa

