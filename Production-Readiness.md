# Tuotantovalmius

Tämä sivu kuvaa mitä projektista pitää tehdä ennen tuotantokäyttöä. Nykyinen `0.1.0`-tila on MVP/prototyyppi: CI on olemassa, mutta CD, tuotantoallekirjoitus, admin-auth ja tiukat Firestore-säännöt puuttuvat.

## Nykytila

- Sovellus on Android-prototyyppi; iOS ei kuulu nykyiseen scopeen.
- GitHub Actions ajaa CI:n: lint, typecheck, testit ja Android debug build.
- CD-putkea ei ole: workflow ei julkaise artefakteja, tee release-buildia, allekirjoita pakettia eikä deployaa jakelukanavaan.
- Admin-näkymä on UI:ssa kaikkien käyttäjien saavutettavissa.
- Firestore käyttää Web SDK:ta ilman sovelluksen sisäistä autentikointia.
- Android release käyttää vielä debug-keystorea `android/app/build.gradle`-tiedostossa.

## Tuotantoon siirtymisen minimivaatimukset

### 1) Rajaa admin-toiminnot

- Lisää käyttäjän tunnistautuminen ennen `Admin`-näkymää.
- Toteuta admin-rooli esimerkiksi Firebase Authin custom claimilla tai erillisellä roolidokumentilla.
- Piilota hallintapainike tavallisilta vastaajilta.
- Estä suora navigointi admin-routeen, jos käyttäjä ei ole admin.
- Varmista, että Firestore-säännöt suojaavat kirjoitukset myös silloin, jos UI:ta kierretään.

### 2) Tiukenna Firestore security rules

Tuotannossa ei saa käyttää `allow read, write: if true` -sääntöjä.

Suositeltu perusjako:

- `questionnaires`: tavalliset käyttäjät voivat lukea vain aktiivisen kyselyn, admin voi luoda ja päivittää.
- `evaluations` ja `responseSessions`: vastaaja voi kirjoittaa vain oman vastaussessionsa datan.
- vienti- ja hallintatoiminnot: vain admin.
- `sessions` ja legacy-kokoelmat: säilytä vain jos niitä tarvitaan, muuten lukitse tai poista käytöstä.

Ennen tuotantoa testaa säännöt Firebase Emulatorilla tai Firebase Consolen Rules Playgroundilla.

### 3) Määritä tuotanto-Firebase

- Luo erillinen Firebase-projekti tuotannolle.
- Älä käytä samaa projektia kehityksessä ja tuotannossa.
- Määritä tuotannon `.env` erillisessä salaisuuksien hallinnassa, ei repossa.
- Tarkista, että `FIREBASE_API_KEY`, `FIREBASE_PROJECT_ID` ja muut Firebase-asetukset osoittavat oikeaan ympäristöön.
- Poista seed-data tai pidä se vain dev/staging-projekteissa.

### 4) Tee Android release signing

Korvaa debug-allekirjoitus oikealla release-keystorella.

Tarvittavat päätökset:

- käytetäänkö Play App Signingia
- missä release-keystore säilytetään
- miten keystore, alias ja salasanat annetaan CI:lle salaisuuksina

`android/app/build.gradle` ei saa tuotannossa käyttää `signingConfigs.debug` release-buildille.

### 5) Lisää CD-putki

Nykyinen `.github/workflows/ci.yml` on vain CI. Tuotantoon tai pilottijakeluun tarvitaan erillinen julkaisuputki.

Vaihtoehdot:

- sisäinen testaus: Firebase App Distribution
- Play Console internal testing
- manuaalinen GitHub Release, johon liitetään allekirjoitettu APK/AAB

CD-putken vähimmäisvaiheet:

1. aja `npm ci`
2. aja `npm run lint`
3. aja `npm run typecheck`
4. aja `npm run test`
5. rakenna release APK tai AAB
6. allekirjoita build tuotantoavaimella
7. julkaise artefakti valittuun jakelukanavaan
8. tallenna versionumero ja release notes

### 6) Vahvista release-build oikealla laitteella

Tee smoke test vähintään yhdellä oikealla Android-laitteella:

- sovellus käynnistyy ilman Metroa
- Firebase-konfiguraatio toimii tuotantoympäristössä
- aktiivinen kysely latautuu
- näytteiden arviointi toimii
- taustatiedot tallentuvat
- vastaussessio syntyy Firestoreen
- admin-toiminnot eivät näy tavalliselle käyttäjälle
- admin voi luoda tai tuoda kyselyn
- tulosvienti toimii vain adminilla

### 7) Tarkista tietosuoja ja data

Koska sovellus tallentaa vastausdataa Firestoreen, ennen tuotantoa pitää varmistaa:

- mitä henkilötietoa kerätään
- tarvitaanko suostumusnäkymä
- kuinka kauan dataa säilytetään
- kuka saa lukea ja viedä tulokset
- miten data poistetaan pyynnöstä
- onko vastausdata anonymisoitua vai pseudonymisoitua

Jos sovellus kerää ikää, sukupuolta tai muuta taustatietoa, käsittelyperuste ja tietosuojateksti pitää dokumentoida.

## Production-ready checklist

- [ ] Admin-näkymä vaatii kirjautumisen ja admin-roolin.
- [ ] Firestore rules estävät luvattoman lukemisen ja kirjoittamisen.
- [ ] Tuotannolle on erillinen Firebase-projekti.
- [ ] Seed-skriptiä ei ajeta tuotantoon vahingossa.
- [ ] Android release signing käyttää oikeaa keystorea.
- [ ] CI ajaa edelleen lint, typecheck, testit ja buildin.
- [ ] CD rakentaa ja julkaisee allekirjoitetun release-artefaktin.
- [ ] Release-build on testattu oikealla laitteella ilman Metroa.
- [ ] Tietosuoja, suostumus ja datan säilytys on hyväksytty.
- [ ] `CHANGELOG.md` ja GitHub Release vastaavat julkaistua versiota.
- [ ] Rollback-ohje on tiedossa, jos julkaisu pitää perua.

## Suositeltu etenemisjärjestys

1. Lukitse Firestore-säännöt ja admin-käyttö.
2. Luo erillinen production Firebase -projekti.
3. Lisää Android release signing.
4. Lisää CD ensin sisäiseen testijakeluun.
5. Tee hyväksymistestaus oikealla datalla ja oikealla laitteella.
6. Julkaise vasta, kun security, privacy ja rollback ovat kunnossa.
