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

