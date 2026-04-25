# Vaatimuskartta (Task -> toteutus)

Tama sivu mapittaa annetun tehtavan vaatimukset projektin nykyiseen toteutukseen.

## Tiivistelma

- MVP-ydintoiminnot on toteutettu: dynaaminen kysely, satunnaistettu naytejarjestys, arviointi, taustatiedot, online-tallennus ja vienti (CSV/XLS).
- Oletuskieli on suomi ja i18n-rakenne tukee laajennusta.
- Alusta on prototyypissa Android; iOS on rajattu toistaiseksi pois.
- Saavutettavuuden osalta perusasiat on huomioitu, mutta erillinen WCAG-/seniori-kaytettavyysvalidointi on jatkokehitysta.

## Vaatimusten toteutuminen

| Vaatimus | Status | Miten toteutettu | Missa |
|---|---|---|---|
| Helppokayttoinen mobiili-UI | Toteutettu (MVP) | Selkea flow, isot CTA-painikkeet, palaute- ja virhetilat | `src/screens`, `src/components`, `docs/wiki/UI-design-Arviointiflow-MVP.md` |
| Kyselyjen muokattavuus | Toteutettu | Admin-nakyma: manuaalinen luonti + JSON-tuonti | `src/screens/AdminScreen.tsx`, `src/services/questionnaireService.ts` |
| Dynaamiset kyselyt online-lahteesta | Toteutettu | Aktiivinen kysely haetaan Firestoresta (`questionnaires`), UI renderoi kysymystyypin mukaan | `src/services/studyService.ts`, `src/screens/EvaluationScreen.tsx` |
| Paivitysten automaattinen tarkistus | Toteutettu (MVP-taso) | Kysely haetaan sovelluksen latauksessa ja sessiota resetoidessa | `src/context/SampleContext.tsx` |
| Naytteet koodeina / blind | Toteutettu | Kayttajalle naytetaan sample-koodi, ei tuotetietoja | `src/screens/SampleScreen.tsx`, `src/screens/EvaluationScreen.tsx` |
| Satunnaistettu naytejarjestys | Toteutettu | Jokaiselle vastaussessiolle shuffle + jarjestys talteen | `src/utils/shuffleSamples.ts`, `src/context/SampleContext.tsx`, `src/services/evaluationService.ts` |
| 0-10 asteikko + CATA | Toteutettu | `scale` ja `multiSelect` renderointi + validointi | `src/types/questionnaire.ts`, `src/screens/EvaluationScreen.tsx` |
| Taustatiedot lopussa (ika, sukupuoli, jne.) | Toteutettu | Erillinen taustatietonakyma, tallennus `responseSessions`-kokoelmaan | `src/screens/BackgroundInfoScreen.tsx`, `src/services/responseSessionService.ts` |
| Tulosten upload online-palveluun | Toteutettu | Tallennus Cloud Firestoreen | `src/services/evaluationService.ts`, `src/services/responseSessionService.ts` |
| Tulosten lataus standardiformaatissa | Toteutettu | Vienti CSV tai XLS (Excel-yhteensopiva tab-eroteltu sisalto) | `src/services/resultsExportService.ts`, `src/screens/AdminScreen.tsx` |
| Oletuskieli suomi + lokalisointi | Toteutettu | Oletuskieli `fi`, fallback `en`, runtime-kielenvaihto FI/EN | `src/locales/index.ts`, `src/components/StudyAppBar.tsx` |
| Alustavalinta + tuleva monialustatuki | Toteutettu (rajauksena) | Android prototyyppialusta, iOS rajattu pois tassa vaiheessa | `package.json` (`ios` skripti estetty), `README.md` |
| Minimiystavallinen kyselyiden hallinta palveluun | Toteutettu | Admin UI: luo, tuo, aktivoi, paivita vientikohteet | `src/screens/AdminScreen.tsx` |
| Vapaa/open-source komponentit | Toteutettu | RN, Firebase SDK, i18next jne. avoimen lahdekoodin riippuvuuksia | `package.json`, `licenses.json` |
| Projektin lisenssi | Toteutettu | Apache-2.0 | `LICENSE` |

## Tarkennukset vaatimustulkintaan

### Saavutettavuus, seniorit ja varisokeus

Nykytilassa on toteutettu perusasioita:

- isot painikepinnat ja selkea hierarkia
- kontrastiltaan tumma teksti vaalealla taustalla
- `accessibilityLabel`-teksteja useissa toiminnoissa

Jatkoon suositellaan erillinen validointi:

- WCAG-kontrastimittaus kaikille tilavareille
- suuret fontit / dynaaminen tekstikoko kayttajakohtaisesti
- ruudunlukijapolkujen auditointi koko flowlle

### XLS-vienti

`xls`-vienti tuottaa Excel-yhteensopivan tiedostonimen ja MIME-tyypin, mutta sisalto rakennetaan tab-eroteltuna tekstina. MVP-kayttoon taman tavoite on nopea avattavuus taulukkolaskentaan ilman erillista binaarikirjastoa.

## Testausnakyma vaatimuksiin

- palvelukerroksessa on testit mm. arvioinnille, sessioille ja viennille
- CI ajaa lint + typecheck + test + Android debug build

Katso tarkemmin:

- `docs/wiki/Testing-and-CI.md`
- `docs/wiki/Data-and-Firebase.md`
- `docs/wiki/UI-design-Arviointiflow-MVP.md`
- `docs/wiki/Kaannokset-i18n.md`

