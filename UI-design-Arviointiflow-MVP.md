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

- `title`: 28/34, weight 700, letterSpacing -0.5
- `h2`: 18/24, weight 700
- `body`: 16/24, weight 500
- `caption`: 13/18, weight 600
- `button`: 17/22, weight 700, letterSpacing 0.5

### Spacing-scale (src/theme/spacing.ts)

- `xs`: 4
- `sm`: 8
- `md`: 16
- `lg`: 24
- `xl`: 32

### Kaytto-ohjeet (MVP)

- Kayta CTA-painikkeissa ensisijaisesti yhdistelmaa `primary + onPrimary`.
- Kayta `surface` korttitaustoissa ja `background` sivun runkotaustassa.
- Pida vertikaalinen rytmi 8px-askelilla (`sm`, `md`, `lg`, `xl`).
- Priorisoi `body` leipatekstiin, `caption` metadataan ja `h2/title` otsikoihin.
- Virhe- ja onnistumistilat: `error` ja `success` vain tilaviestintaan, ei primaariksi brandeiksi.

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

