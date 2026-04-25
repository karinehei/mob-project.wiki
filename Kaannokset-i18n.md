# Käännökset (i18n)

Tämä sivu kuvaa, miten käännökset on toteutettu projektissa, mitä kuuluu kääntää ja mitä ei.

## Miten i18n on tehty

- Kirjasto: `i18next` + `react-i18next`
- Alustus: `src/locales/index.ts`
- Käännöstiedostot:
  - `src/locales/fi.json`
  - `src/locales/en.json`
- Oletuskieli: `fi`
- Fallback-kieli: `en`

Kielet alustetaan näin:

- `resources.fi.translation` <- `fi.json`
- `resources.en.translation` <- `en.json`

UI käyttää tekstejä `useTranslation()`-hookilla:

- `const { t } = useTranslation();`
- `t('home.start_evaluation')`

Kielen vaihto on toteutettu `StudyAppBar`-komponentissa (`FI` / `EN`), joka kutsuu:

- `i18n.changeLanguage('fi')`
- `i18n.changeLanguage('en')`

## Mitä käännetään

Käännä kaikki käyttäjälle näkyvä teksti:

- näkymien otsikot ja leipätekstit
- napit, CTA:t, lomakelabelit, placeholderit
- virheilmoitukset ja onnistumisviestit
- saavutettavuustekstit (`accessibilityLabel`, aria-tyyppiset avaimet)
- navigaatiotekstit

## Mitä ei yleensä käännetä

- tekniset tunnisteet ja avaimet (esim. `question.id`, `responseSessionId`)
- datamallin kenttänimet, joita backend odottaa muuttumattomina
- brändi-/tuotenimi, jos päätetty pitää samana kaikilla kielillä (esim. `Food_Study`)
- kysymysrungon tekninen skeema (käännös tehdään arvotasolla, ei avainten nimissä)

## Avainten nimeämiskäytäntö

Nykyinen rakenne on ryhmitelty domaineittain:

- `common.*`
- `navigation.*`
- `appBar.*`
- `home.*`
- `sample_screen.*`
- `eval_screen.*`
- `result_screen.*`
- `admin_screen.*`
- `background_info.*`

Suositus:

- käytä `snake_case`-avaimia nykyisen tyylin mukaisesti
- lisää uusi avain aina sekä `fi.json` että `en.json` tiedostoon samassa commitissa
- pidä avain semanttinen (mitä teksti tekee), ei paikkaan sidottu random-teksti

## Käytännön workflow uuden tekstin lisäämiseen

1. Lisää avain `fi.json`:iin.
2. Lisää vastaava avain `en.json`:iin.
3. Käytä avainta komponentissa `t('...')`.
4. Testaa molemmat kielet app barin FI/EN -vaihtajalla.
5. Varmista, että myös saavutettavuusteksti on käännetty.

## Laadun tarkistuslista

- [ ] Avain löytyy molemmista kielitiedostoista
- [ ] Käännös ei katkea UI:ssa (pitkät tekstit)
- [ ] Muuttujat (`{{sampleCount}}`) toimivat molemmilla kielillä
- [ ] Virhe- ja lataustilat on lokalisoitu
- [ ] Accessibility-tekstit on lokalisoitu

## Tyypilliset virheet (ja miten vältetään)

- **Puuttuva avain toisesta kielestä** -> pidä "always pair" -sääntö (`fi` + `en` yhdessä)
- **Hardkoodattu teksti komponentissa** -> siirrä locale-jsoniin
- **Epäyhtenäinen terminologia** -> käytä samaa termiä koko domainissa (esim. "kysely", "näyte")
- **Tekninen virheviesti käyttäjälle** -> käännä käyttäjäystävälliseksi locale-avaimella

